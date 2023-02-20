This page is a documentation on the latest backend standards.

## Main things to note

- Use GitHub copilot.
- Anytime you are working with IDs, use the boxed type `Long` instead of the primitive `long`. This includes the model (Change it if you have to).
- Always have braces `{}` wrapping blocks, even if its a single statement `if`/`for`/`while` block.
- Don't use `var`. Java is a strongly typed language so embrace it.
- Apply autoformatting to your files before you push changes. yes, I know that the autoformatter can make things uglier.

## Overall structure
Note the project's [architecture](https://drive.google.com/file/d/1Ll0Bo85NWB11AeKnq7SNqNbzNTKLsBT_/view) which specifies the components of the backend, and which ones communicates with which.

## What to expect from the frontend
The front end always sends data in the request body of the request, the backend should respond accordingly.
This means the backend should define Data Transfer Objects (DTOs) which Spring will use to deserialize to Java Objects.

#### Examples
In the below example of a Create Controller method, the deserialized object is called `body`

```java
public ResponseEntity<PersonResponseDto> createPerson(@RequestBody PersonRequestDto body) {
    Person person =
            personService.createPerson(
                    body.getEmail(),
                    body.getUsername(),
                    body.getFirstName(),
                    body.getLastName(),
                    body.getPassword(),
                    body.getProfilePicture(),
                    body.getEnrolledCourses(),
                    body.getUniversityId()
                );
    return new ResponseEntity<PersonResponseDto>(
        PersonResponseDto.createDto(person), HttpStatus.CREATED);
}
```
And the below is a controller example of a get method
```java
public ResponseEntity<PersonResponseDto> getPerson(@RequestBody PersonRequestDto body) {
    return new ResponseEntity<PersonResponseDto>(
            PersonResponseDto.createDto(personService.getPerson(body.getId())),
            HttpStatus.CREATED);
}
```
Notice how we are only using the id of the body, and that we don't care if the other fields of `PersonRequestDto` were even sent in the request or not.


## Backend responses
### Errors
Errors are thrown from the Service layers.
You do this by throwing an instance of a custom class `ServiceLayerException`. The instance of this class has two parameters, the HTTP status and the message of the exception.

#### Example
Inside the person service class:
```java
 public Person createPerson(
            String email,
            String username,
            String firstName,
            String lastName,
            String password,
            String profilePicture,
            List<Long> enrolledCoursesIds,
            Long universityId) {

        // Validate input isn't null or blank (Error -> 400)
        if (email == null || email.isEmpty()) {
            throw new ServiceLayerException(HttpStatus.BAD_REQUEST, "Email cannot be null or empty");
        }

        // Validate that email is unique (Error -> 409)
        if (personRepository.findByEmail(email) != null) {
            throw new ServiceLayerException(HttpStatus.CONFLICT,
                    String.format("Email '%s' already exists in system", email));
        }

        // Validate that university exists (Error -> 404)
        if (universityRepository.findById(universityId).orElse(null) == null) {
            throw new ServiceLayerException(HttpStatus.NOT_FOUND,
                    String.format("University with id '%d' not found", universityId));
        }

        // rest of code...
}
```

Notice how the http status returned are common to the error type.

The full list of possible errors is below:

<html>
<body>

<!--StartFragment-->
Error Type | HTTP Status Code
-- | --
Null/Empty/Invalid field format | 400 Bad Request
Unique constraint violation | 409 Conflict
Referenced an entity's id that isn't in the db | 404 Not Found
Unauthorized access | 401 Unauthorized

<!--EndFragment-->
</body>
</html>

Second, the exception message that is returned to the front end should be descriptive, highlighting the parameter(s) that caused the exception, ie `"Email '%s' already exists in system"` and  `"University with id '%d' not found"`.

### Success responses

When there is no issues with the backend, return the following along the response body of the process.

<html>
<body>
<!--StartFragment-->

Success Message | HTTP Status Code
-- | --
Request successful | 200 OK
Resource created successfully | 201 Created

<!--EndFragment-->
</body>
</html>

## Annotations
### Mapping URL
- The mapping url is always lower case.
- The mapping url should never have parameters as data is shared through the body only.
- The mapping should be the entity itself, unless the endpoint is supposed to be more complicated, ie the update enrolled courses endpoint for a person can be mapped to url `/person/courses`

### Response status
Each controller method defines which HTTP code is considered the 'success' case. In our scenario, we only have `CREATED` and `OK`: 
`@ResponseStatus(HttpStatus.CREATED)` For creating resources and `@ResponseStatus(HttpStatus.OK)` for everything else.


### Api responses
For each controller methods, you define the possible responses that can arise from the endpoints.
**You can define the responses at the class level if all methods share these responses**
```java
@RestController
@ApiResponses(value = {
        @ApiResponse(responseCode = "201", description = "Person created"),
        @ApiResponse(responseCode = "400", description = "Invalid input"),
        @ApiResponse(responseCode = "404", description = "Referenced resource not found"),
        @ApiResponse(responseCode = "409", description = "Unique constraint violation")
})
public class PersonRestController {
    // ...
}
```
Next, for each controller method, you 
