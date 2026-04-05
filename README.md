# Smart Tracking and Automated Spray Hub (STASH)

STASH is an IoT project that allows my cats to get their own catnip, consisting of two main parts:

**[The sprayer assembly](https://github.com/ethan-pt/sprayer-assembly)**, which goes in-depth with the hardware I used, and the firmware I wrote, and **[the sprayer API](https://github.com/ethan-pt/catnip-dispenser-api)**, which details how I interact with the little gizmo I built on the backend.

This repo serves as a general overview of the project with links to repos containing the actual code and some high-level architecture. For more in-depth information about this project, I've linked both repos above.

## High-Level Architecture

```sh
    [ Physical Button ]
            |
            v
        [ ESP32 ]
            |
            |  <- HTTP POST (API key authenticated)
            v
    [ FastAPI Server ]
            |
            v
      [ CV Pipeline ]
            |
            v
   [ Decision Response ]
            |
            v
[ Servo-Controlled Spray ]
```
