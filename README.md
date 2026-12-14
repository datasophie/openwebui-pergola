# Deploy Open WebUI on Pergola

[Pergola](https://docs.pergola.cloud/docs/overview) is a deployment and runtime platform for web and server applications, a high-availability cluster with auto-scaling, failover handling, fully managed TLS certificates and much more.

[Open WebUI](https://github.com/open-webui/open-webui) is a self-hosted AI chat interface for OpenAI-compatible APIs and Ollama. It has user management, tools, a model picker for any number of providers and built-in retrieval-augmented generation (RAG), so you can chat with your documents. Your chats and documents stay on your own storage.

You can deploy your personal isolated Open WebUI instance on Pergola in a matter of minutes, just follow the steps below.

---
## Deployment Steps

If you do not have a Pergola account yet, signup here: https://console.pergola.cloud

You can use the [CLI](https://get.pergo.la/cli) as described below, or follow the same steps in the [web UI](https://console.pergola.cloud).

### 1. Create your Project

```sh
# Generate a unique project ID
PROJECT_ID="my-openwebui-$(openssl rand -hex 2)"

pergola create project $PROJECT_ID \
  --git-url https://github.com/datasophie/openwebui-pergola.git \
  --display-name "My Open WebUI"
```

---
### 2. Push Build
Push the build, it will run in the background:
```sh
pergola push build -p $PROJECT_ID
```
This may take a few minutes, but you can proceed with the next steps.

---
### 3. Create a Stage
This will be your personal Open WebUI environment:
```sh
pergola create stage dev -p $PROJECT_ID --type dev
```
You can create as many Stages as you wish.

---
### 4. Set your admin account
On the first start, Open WebUI creates your admin account from `WEBUI_ADMIN_EMAIL` and `WEBUI_ADMIN_PASSWORD` and turns the public sign-up off. Bind them **before the first Release**. Otherwise the first visitor of your public URL can sign up and becomes the admin.
```sh
# Your e-mail is your login name
WEBUI_ADMIN_EMAIL="you@example.com"
# Generate a random initial password
WEBUI_ADMIN_PASSWORD=$(openssl rand -hex 16)

# Bind them to the stage
pergola add config-data default -p $PROJECT_ID -s dev \
  --env WEBUI_ADMIN_EMAIL=$WEBUI_ADMIN_EMAIL \
  --env WEBUI_ADMIN_PASSWORD=$WEBUI_ADMIN_PASSWORD

# Show the initial password
echo "your initial admin password: $WEBUI_ADMIN_PASSWORD"
# or retrieve it from Pergola
pergola list config-data -p $PROJECT_ID -s dev default --with-values
```

---
### 5. Connect your model provider
Open WebUI works with any OpenAI-compatible API. Bind the provider's base URL and your API key to your Stage. Both are required, otherwise the Release fails with `Environment entry 'OPENAI_API_BASE_URL' is not fulfilled by configuration data`:
```sh
pergola add config-data default -p $PROJECT_ID -s dev \
  --env OPENAI_API_BASE_URL=https://api.openai.com/v1 \
  --env OPENAI_API_KEY=<your_api_key>
```
For another provider, use its OpenAI-compatible base URL instead of `https://api.openai.com/v1`.

---
### 6. Push Release once Build is ready
```sh
# Check if your build is ready
pergola list builds -p $PROJECT_ID

# Once ready, push a new release with the latest build and your configuration
pergola push release -p $PROJECT_ID -s dev -b main_b1 -c default

# Get URL of the just deployed Open WebUI
pergola list components -p $PROJECT_ID -s dev
```

The first start can take a while. The image is large, and Open WebUI downloads its local embedding model into the persistent storage once.

---
### 7. Restrict CORS to your URL
Open WebUI allows requests from any origin (`*`) by default. Restrict the allowed origin to the URL Pergola has provided above and re-release:
```sh
pergola add config-data default -p $PROJECT_ID -s dev \
  --env CORS_ALLOW_ORIGIN=https://<your_open_webui_url>

pergola push release -p $PROJECT_ID -s dev -c default
```
The value must be the exact origin, meaning `https://` and the host, with no path and no trailing `/`. Otherwise the chat cannot connect.

🚀 **That's it! Your Open WebUI is live at the URL Pergola has provided above.**

Sign in with your `WEBUI_ADMIN_EMAIL` and `WEBUI_ADMIN_PASSWORD`, then change the password in your account settings. You no longer need the initial password, so you can remove it from Pergola:
```sh
pergola remove config-data default -p $PROJECT_ID -s dev --key WEBUI_ADMIN_PASSWORD
```

---
## Operate

You can `bash` into your environment:
```sh
pergola exec open-webui -p $PROJECT_ID -s dev -- bash
```

or follow the logs:
```sh
pergola logs component open-webui -p $PROJECT_ID -s dev
```

**Any command you run is executed seamlessly *inside* the Stage, not on your local machine.**

---
### Configuration options

The [pergola.yaml](pergola.yaml) maps the data directory `/app/backend/data` to a persistent storage, so your chats and documents stay after restarts and re-releases. The data directory holds the SQLite database, the vector database, uploads, the model cache and the generated session secret.

You can manage the following configuration data on Pergola:

| Key | Description | Default |
|---|---|---|
| `WEBUI_ADMIN_EMAIL` | Login e-mail of the admin account that Open WebUI creates on the first start; ignored once any user exists | *(none)* must be set before first Release |
| `WEBUI_ADMIN_PASSWORD` | Initial password of that admin account; ignored once any user exists | *(none)* must be set before first Release |
| `OPENAI_API_KEY` | API key of an OpenAI-compatible provider | *(none)* must be set before first Release |
| `OPENAI_API_BASE_URL` | Base URL of an OpenAI-compatible API | *(none)* must be set before first Release |
| `CORS_ALLOW_ORIGIN` | Allowed browser origins, separated by `;` | `*` |

Re-release (with same Build) after changing any of the configuration data keys above. See [Pergola Stage Configuration](https://docs.pergola.cloud/docs/reference/configurations) for further details.

Open WebUI stores most settings in its database. `OPENAI_API_KEY` and `OPENAI_API_BASE_URL` only fill that database on the first start. After that, change them in the Open WebUI Admin Panel. The [pergola.yaml](pergola.yaml) turns Ollama off with `ENABLE_OLLAMA_API=false`, because no Ollama server runs next to Open WebUI. Switch it on in the Open WebUI Admin Panel if you have an Ollama server that the Stage can reach.

Open WebUI generates the session secret on the first start and stores it at `/app/backend/data/.webui_secret_key`, so logins stay valid after restarts.

You can add further [Open WebUI environment variables](https://docs.openwebui.com/reference/env-configuration) to `env` in the [pergola.yaml](pergola.yaml) of your fork.

---
## Customisation

The container filesystem is ephemeral - every restart wipes manual changes outside `/app/backend/data`. To upgrade or customise Open WebUI, fork this repository, change the pinned image tag in [pergola.yaml](pergola.yaml) and point your [Pergola Project](https://docs.pergola.cloud/docs/reference/projects) to your new repository. Open WebUI migrates its database on start, so create a backup before upgrading.

Run a single instance only. The SQLite database and the embedded vector database do not support scaling out.

Open WebUI is licensed under the [Open WebUI License](https://github.com/open-webui/open-webui/blob/main/LICENSE), which requires keeping the "Open WebUI" branding. This template does not change it.

## Contributing

Pull requests are always welcome! Thank you.
