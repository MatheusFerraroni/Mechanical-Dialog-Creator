# Mechanical Dialog Creator

This repository keeps a complete version of Mechanical Dialogue Creator (MDC) in one checkout. A Python service creates scenarios and coordinates turns. A React interface lets participants turn those instructions into a conversation in Brazilian Portuguese.

The included scenario is a pizza order. A participant might be asked to request a change to the order. The next writer sees the conversation and responds as the restaurant. The saved dialogue contains the words the participants chose.

## Which version should I use?

For a new local demonstration, start with the separate [MDC-server](https://github.com/MatheusFerraroni/MDC-server) and [MDC-client](https://github.com/MatheusFerraroni/MDC-client) repositories. Their setup instructions match each other.

Use this checkout to study the combined implementation. The two layouts differ in ways that affect setup.

| | This checkout | Separate repositories |
| --- | --- | --- |
| Server connection | Enter the URL and shared key on the first screen | Configure the client environment before startup |
| Participant state | Passed to the chat page in the URL | Stored in browser local storage |
| Sample generator | 1,000 numbered scenarios | 20 numbered scenarios |

**Use fictional participants on a trusted local machine.** This version includes the shared key and participant details in the chat URL. They can appear in browser history and copied links. Keep the server local, use disposable values and avoid sharing chat URLs or raw records.

## Run the combined version

Start in the repository root. The [server requirements](server/requirements.txt) include Flask 2.1.2 and NumPy 1.22.4. Use a compatible Python version such as 3.9 or 3.10.

In the first terminal, generate the scenarios and start Flask. Run the generator only in a fresh scenario directory because it overwrites numbered text files.

```sh
cd server
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
(cd stories && python sample_generator.py)
FLASK_APP=server python -m flask run --host 127.0.0.1 --port 8888
```

In a second terminal, start the browser client with Node.js and npm.

```sh
cd client
npm ci
HOST=localhost npm start
```

Open `http://localhost:3000/Mechanical-Dialog-Creator/`. Enter `http://localhost:8888/` as the server URL, including the trailing slash. The test key must match the local `server/configs.json`. Register a fictional participant and follow the first instruction. Use another browser profile for a second writer.

## Follow a turn through the code

1. The [scenario generator](server/stories/sample_generator.py) walks the [dialogue graph](server/stories/stories_generator.py) and fills in details such as flavours, delivery addresses and payment methods.
2. The [story manager](server/MDC.py) imports the text files at startup, creates JSON records and tracks which stories are available. Existing IDs keep their saved progress.
3. The [entry screen](client/src/App.js) identifies the participant. The [chat screen](client/src/Chat.js) displays the assigned script and submits the current turn to the [Flask API](server/server.py).
4. The server checks the turn position, saves the contribution and looks for the next assignment. A completed conversation and a discarded one have distinct final states.

With the supplied paths, generated scripts live in `server/stories/`. Runtime state goes under `server/server/`, including the participant registry and `processed_stories/`. Treat that directory as private.
