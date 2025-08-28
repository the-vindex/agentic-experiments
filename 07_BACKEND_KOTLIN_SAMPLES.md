# Code Samples: Kotlin Backend

## 1. Directory Structure

```

/src
├── main
│   └── kotlin
│       └── com/example
│           ├── Application.kt  // Main entry point & Ktor module setup
│           ├── plugins         // Ktor plugins (serialization, routing)
│           ├── routes
│           │   └── UserRoutes.kt
│           ├── services
│           │   └── UserService.kt
│           └── repositories
│               └── UserRepository.kt
└── test
└── kotlin
└── com/example
└── UserServiceTest.kt

```

## 2. Ktor Route with kotlinx.serialization

The `@Serializable` annotation enables automatic JSON conversion.

```kotlin
// com/example/routes/UserRoutes.kt
package com.example.routes

import io.ktor.server.application.*
import io.ktor.server.request.*
import io.ktor.server.response.*
import io.ktor.server.routing.*
import kotlinx.serialization.Serializable

// Assumes UserService is injected via Koin
fun Route.userRouting(userService: UserService) {
    route("/users") {
        post {
            val userRequest = call.receive<UserCreateRequest>()
            val newUser = userService.createUser(userRequest)
            call.respond(HttpStatusCode.Created, newUser)
        }
    }
}

@Serializable
data class UserCreateRequest(val email: String, val name: String)

@Serializable
data class UserResponse(val id: Int, val email: String, val name: String)
```

## 3. JUnit 5 / MockK Unit Test for a Service

This test uses `runBlocking` to test suspend functions and MockK to mock the repository.

```kotlin
// com/example/services/UserServiceTest.kt
package com.example.services

import io.mockk.coEvery
import io.mockk.mockk
import kotlinx.coroutines.runBlocking
import org.junit.jupiter.api.Test
import kotlin.test.assertEquals

class UserServiceTest {
    private val userRepository: UserRepository = mockk()
    private val userService = UserService(userRepository)

    @Test
    fun `createUser should return a new user`() = runBlocking {
        // Given
        val request = UserCreateRequest("test@example.com", "Test User")
        val expectedUser = UserResponse(1, request.email, request.name)
        
        coEvery { userRepository.findByEmail(request.email) } returns null
        coEvery { userRepository.create(request) } returns expectedUser

        // When
        val result = userService.createUser(request)

        // Then
        assertEquals(expectedUser, result)
    }
}
```
