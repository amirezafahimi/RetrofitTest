# RetrofitTest

A small Android app for practising **Retrofit**, **RecyclerView** and the **MVP** pattern in Java. It uses the free test API [JSONPlaceholder](https://jsonplaceholder.typicode.com/).

## What it does

1. Loads a list of users and shows it.
2. When you tap a user, opens that user's posts.

| Request | Used for |
|---|---|
| `GET /users` | The list of users |
| `GET /posts?userId={id}` | The posts of one user |

## Code

All paths are under `app/src/main/java/com/example/amirreza/retrofit/`.

| Path | Content |
|---|---|
| `user/` | The user list: fragment, presenter and list adapter |
| `post/` | The post list: fragment, presenter and list adapter |
| `data/UserRepository.java`, `data/PostRepository.java` | Load the data for the presenters |
| `data/source/` | The Retrofit interface and client |
| `data/model/` | `User` and `Post`, read with Gson |
| `activity/MainActivity.java` | Switches between the two fragments |

A fragment asks its presenter for data, the presenter asks the repository, and the result comes back to the fragment to show.

## Run

1. Clone the repository and open it in Android Studio.
2. Let Gradle sync, then run the `app` module on an emulator or phone (Android 4.0.3, API 15, or newer).

This is a 2018 project (Gradle 4.4, Android Gradle Plugin 3.1.3, Support Library 27). A recent Android Studio may need JDK 8 for Gradle, or an upgrade of these versions, before it builds.

The app needs an internet connection.
