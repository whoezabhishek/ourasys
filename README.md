Sure! Here's the translated version of the provided content, with the name changed to **Ourasys**:

---

<!-- # Ourasys - Enhanced Version -->

<h1 align="center">Ourasys</h1>
<div align="center">
  <p><em>Based on the original project <a href="https://github.com/ChatGPTNextWeb/ChatGPT-Next-Web">ChatGPTNextWeb</a>, an enhanced version</em></p>
  <p><strong>Branch Node: 2.12.3, focused on maintaining OpenAI type channels</strong></p>

  <p>
    <a href="#new-features">Features</a> •
    <a href="#environment-variables">Configuration</a> •
    <a href="#platform-setup">Deployment</a> •
    <a href="#roadmap">Roadmap</a>
  </p>
</div>

## Quick Start

### Docker Image

* DockerHub: `justma/chatgpt-next-chat:latest`
* GitHub: `ghcr.io/qabot-zh/chatgpt-next-chat:latest`

<a href="#platform-setup">Quick Deployment</a>

## New Features

### 🔍 User Experience Optimization

* **Model Selector Optimization**

  * Configurable model descriptions, supporting model search
  * Configurable model tags for quick classification and filtering
  * `@` trigger for model search and changes, immersive keyboard input experience
* **Quick Chat History Search**

  * Efficient search for past conversations
* **Pure Text File Upload**

  * Following the [DeepSeek official practice template](https://github.com/deepseek-ai/DeepSeek-R1?tab=readme-ov-file#official-prompts)
* **Custom Sidebar**

  * Supports HTML style customization
* **Pinned Messages in Sidebar**

  * Intuitive retention of important conversation history
* **Floating Information Bar**

  * Intuitive view of request load and supports quick editing
  * Access via: Settings → Personalization → Enable Floating Ball
* **Custom CSS**

  * Unlimited creativity, [custom theme experience](https://nextchat-theme.pages.dev)
  * Access via: Settings → Personalization → Custom CSS
* **Parameter Injection**

  * Supports setting/overriding request parameters through the front-end `parameter override` feature, flexibly adapting to personalized API functions (affects the entire conversation on the current device)
  * Supports injecting request parameters per `model name` through environment variables, fine-tuned adjustment of parameters (highest priority, global effect)

    * Common format: `"modelA:key1=val1;key2=val2,modelB:key3=val3"`, models separated by commas, parameters separated by semicolons
    * Supports exact and wildcard matching (e.g., `gpt-*`, `*-4`, `pre*suf`, `*` represents all models)

<div align="center">
  <img src="./docs/images/theme-demo.png" width="100%" alt="Color theme demo">
</div>

### 🔄 Convenient Synchronization and Backup

* **Cloud Backup** - Data synchronization without importing/exporting (requires integration with [file server project](https://github.com/QAbot-zh/go-file-server))

### 🤖 Application Feature Enhancements (Toolbox)

* **AI Model-based Chinese-English Translation**

* **AI Model-based OCR Functionality**

* **AI Model-based Prompt Enhancement Feature**

* **Text Area Enhancements**

  * **Smart Prompt Optimization**
  * **One-click Text Clearing in Input Area**
  * **Batch Text Replacement in Input Area**

### 🐍 Online Python Code Execution

* **One-click Python Code Execution** - Based on [Piston](https://github.com/engineer-man/piston) public service sandbox environment

  * Supports standard input (`stdin`) - Automatically detects `input()` calls and prompts for input
  * Smart code analysis - Detects code with no output statements and provides prompts
  * Security protection - Automatically detects and blocks dangerous operations (network requests, file operations, system calls)

### 🔒 Privacy and Security

* **Regex-based Privacy Masking** (Note: Information security for AI-based features is at your own discretion)

<img src="./docs/images/toolbox.gif"/>

### 📊 Interaction and Display Enhancements

* **Support for `details/summary` Tag Rendering** - Enhances page cleanliness and interactivity

<details>
  <summary>Click to view screenshots</summary>

  <div align="center">
    <img src="./docs/images/details%20tag-rendering.png" width="50%" alt="details tag rendering">
  </div>
</details>

* **Visualization of Thought Process** - Supports `<think>` tag and `reasoning_content` parameter

<details>
  <summary>Click to view screenshots</summary>

  <div align="center">
    <img src="./docs/images/thinking.png" width="100%" alt="Thinking process">
    <p align="center">Thinking...</p>
    <img src="./docs/images/think.png" width="100%" alt="Thought process completed">
    <p align="center">Thought process completed (with added thinking timer)</p>
  </div>
</details>

* **Response Token Statistics** - If the API does not include relevant usage, it's calculated using the GPT-3.5-turbo model encoder

<details>
  <summary>Click to view screenshots</summary>

  <div align="center">
    <img src="./docs/images/completions-stat.png" width="50%" alt="Token statistics">
  </div>
</details>

* **Quick Input Rules**

<img src="./docs/images/expansion-rules.gif"/>

* **Support for Uploading Artifacts and Chat Conversations to Cloudflare KV Space to Generate Shareable Pages**, where chat conversations retain their interactive properties. Please ensure privacy protection when sharing.

### Model Customization Feature Enhancements

* **OpenAI Type Front-end Configuration Support** - One-click to fetch available models (no longer updated, suggest using the more complete **Custom AI Provider** feature)

<details>
  <summary>Click to view screenshots</summary>

  <div align="center">
    <img src="./docs/images/getModels.png" width="50%" alt="Get models feature">
  </div>
</details>

* **Custom AI Providers** - Supports OpenAI/DeepSeek/SiliconFlow types

  * Multi-key configuration for a single channel
  * Key list view, key testing, balance checking
  * Channel-level total balance query
  * Remove invalid test keys
  * Fetch models, model testing
  * Configure model aliases and visual support
  * Supports configuration of chat completion paths
  * Data integration into store, supporting cloud backup

<details>
  <summary>Click to view screenshots</summary>

  <div align="center">
    <img src="./docs/images/customProvider_1.png" width="60%" alt="Custom provider config 1">
    <br><br>
    <img src="./docs/images/customProvider_2.png" width="60%" alt="Custom provider config 2">
    <br><br>
    <img src="./docs/images/customProvider_3.png" width="60%" alt="Custom provider config 3">
  </div>
</details>

### 🖼️ Image Hosting Feature (Optional)

* **⚠️ Warning: Enabling this feature increases response latency, not configured by default**
* Supports automatic uploading of base64 images from AI responses to image hosting services and converting to URLs
* Based on [cf-imgBed](https://cfbed.sanyue.de) image hosting service, requires related project deployment

## Environment Variables

### Core Configuration Variables

| Environment Variable Name | Description                                                              | Default Value            |
| ------------------------- | ------------------------------------------------------------------------ | ------------------------ |
| `CODE`                    | Authorization code, supports multiple codes separated by commas          | -                        |
| `OPENAI_API_KEY`          | **Required**. OpenAI API key, supports multiple keys separated by commas | -                        |
| `BASE_URL`                | Custom OpenAI API request base URL                                       | `https://api.openai.com` |
| `OPENAI_ORG_ID`           | Specify OpenAI Organization ID                                           | -                        |
| `HIDE_USER_API_KEY`       | Set to `1` to prevent users from entering their own API keys             | -                        |
| `DISABLE_GPT4`            | Set to `1` to disable GPT-4 and related advanced models                  | -                        |
| `ENABLE_BALANCE_QUERY`    | Set to `1` to allow users to query API balance                           | -                        |
| `DISABLE_FAST_LINK`       | Set to `1` to prevent parsing parameters via URL                         | -                        |

### Custom Display and Feature Variables

| Environment Variable Name | Description                                                                                                                          | Default Value |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------- |
| `CUSTOM_MODELS`           | List of custom models                                                                                                                | -             |
| `SIDEBAR_TITLE`           | Set sidebar title                                                                                                                    | -             |
| `SIDEBAR_SUBTITLE`        | Set sidebar subtitle, supports HTML parsing                                                                                          | -             |
| `SITE_TITLE`              | Set the website top title                                                                                                            | -             |
| `COMPRESS_MODEL`          | Set the model for title generation and history compression                                                                           | -             |
| `TEXT_PROCESS_MODEL`      | Set model for text tasks                                                                                                             | -             |
| `OCR_MODEL`               | Set OCR model                                                                                                                        | -             |
| `CUSTOM_HELLO`            | Custom greeting message, overrides `bot_hello`                                                                                       | -             |
| `UNAUTHORIZED_INFO`       | Custom error message, overrides default prompt                                                                                       | -             |
| `WHITE_WEBDEV_ENDPOINTS`  | Add allowed WebDAV service addresses                                                                                                 | -             |
| `DEFAULT_INPUT_TEMPLATE`  | Custom default template for user input preprocessing in settings                                                                     | -             |
| `VISION_MODELS`           | Set models with vision capabilities, separate multiple models with commas                                                            | -             |
| `ICON_POSITION`           | Set icon position for message functions, options: `UP`, `DOWN`, `BOTH`                                                               | `DOWN`        |
| `SELECT_LABELS`           | Set model selection tags, separate multiple labels with commas                                                                       | -             |
| `MODEL_PARAMS`            | Specify model injection parameters, models separated by commas, parameters separated by semicolons, supports wildcard matching (`*`) | -             |

### Artifacts/Export Upload to Cloudflare KV to Generate Shareable Link

| Environment Variable Name    | Description                                          | Default Value |
| ---------------------------- | ---------------------------------------------------- | ------------- |
| `CLOUDFLARE_ACCOUNT_ID`      | Cloudflare account ID                                | -             |
| `CLOUDFLARE_KV_NAMESPACE_ID` | KV space ID                                          | -             |
| `CLOUDFLARE_KV_API_KEY`      | Cloudflare token (requires KV operation permissions) | -             |
| `CLOUDFLARE_KV_TTL`          | KV data retention time (in seconds)                  | -             |

### Image Hosting Feature (Optional)

| Environment Variable Name  | Description                                                       | Default Value | Required                      |
| -------------------------- | ----------------------------------------------------------------- | ------------- | ----------------------------- |
| `IMG_UPLOAD_API_URL`       | Image hosting service API URL                                     | -             | Yes                           |
| `IMG_UPLOAD_AUTH_CODE`     | Image hosting service authentication code                         | -             | Depends on deployment service |
| `IMG_UPLOAD_CHANNEL`       | Upload channel (telegram, cfr2, s3)                               | -             | No                            |
| `IMG_UPLOAD_FOLDER`        | Upload directory classification                                   | -             | No                            |
| `IMG_UPLOAD_NAME_TYPE`     | File naming method (default, index, origin, short)                | -             | No                            |
| `IMG_UPLOAD_RETURN_FORMAT` | Return format (default, full) - returns full URL when set to full | -             | No                            |

### Piston Code Execution Feature (Optional)

| Environment Variable Name | Description                              | Default Value                            |
| ------------------------- | ---------------------------------------- | ---------------------------------------- |
| `PISTON_API_URL`          | Piston API service URL                   | `https://emkc.org/api/v2/piston/execute` |
| `PISTON_TIMEOUT`          | Code execution timeout (in milliseconds) | `10000`                                  |

### Configuration Example for Key Settings

#### `CUSTOM_MODELS`: Supports model descriptions through `< >`

<div align="center">
  <img src="./docs/images/model-description.png" width="60%" alt="Model description example">
</div>

#### `SIDEBAR_SUBTITLE`: Sidebar subtitle, supports HTML parsing

```html
<br>
<div style="line-height: 1.8;">
   <div>AI-Chat Demo</div>
   <div>Test sidebar HTML parsing</div>
   <a href="https://github.com/QAbot-zh/ChatGPT-Next-Web" 
      style="color: #1890ff;
               text-decoration: none;
               font-weight: 500;
               transition: all 0.3s ease;
               padding: 2px 4px;
               border-radius: 4px;
               background-color: rgba(24,144,255,0.1);">
      <span style="margin-bottom: 8px;">📦</span> GitHub Project
   </a>
</div>
```

<div align="center">
  <img src="./docs/images/demo.png" width="50%" alt="Sidebar demo">
</div>

#### `ICON_POSITION` Position Example

<div align="center">
  <img src="./docs/images/icon_position.png" width="50%" alt="Icon position demo">
</div>

#### `SELECT_LABELS`: Model filtering tags

<div align="center">
  <img src="./docs/images/select_labels.png" width="50%" alt="Model selection tags demo">
</div>

## Platform Setup

* Vercel Deployment: [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FQAbot-zh%2FChatGPT-Next-Web&env=OPENAI_API_KEY&env=CODE&project-name=chatgpt-next-web&repository-name=ChatGPT-Next-Web)

* [cf pages Deployment](./docs/cloudflare-pages-cn.md)

* serv00 Deployment
  Thanks to [Reno](https://linux.do/u/Reno) for the tutorial:
  [Zero-cost scalable AI chat platform setup, including file server](https://linux.do/t/topic/444807)

* [claw Deployment](https://console.run.claw.cloud/signin?link=4TLWOT0ZFPO3): Docker containerized deployment, quick operation

## Planned Features

* [x] Custom quick input rules
* [ ] Support for image, video generation, and other modalities
* [ ] Support for more model providers
* [ ] Load balancing for mixed model channels
* [ ] Plugin support
* [ ] MCP support
* [ ] Model competition and model combinations

## Acknowledgments

> Projects referenced for ideas or implementations (in no particular order):
>
> * [ChatGPTNextWeb-Langchain](https://github.com/Hk-Gosuto/ChatGPT-Next-Web-LangChain)
> * [ChatgptNextWeb-kiritoko](https://github.com/kiritoko1029/ChatGPT-Next-Web)
> * [ChatgptNextWeb-earlybird](https://github.com/Dogtiti/ChatGPT-Next-Web-EarlyBird)
> * [ChatgptNextWeb-X](https://github.com/Dakai/ChatGPT-Next-Web-X/tree/upload_doc)
> * [NeatChat](https://github.com/tianzhentech/NeatChat)

---

## LICENSE

[MIT](https://opensource.org/license/mit/)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=QAbot-zh/ChatGPT-Next-Web\&type=Date)](https://www.star-history.com/#QAbot-zh/ChatGPT-Next-Web&Date)

## Sponsorship

* User

  * [@XK3023](https://github.com/CXK3023)


Here's the rewritten version of the document, now using **Ourasys** instead of **NextChat**:

---

<!-- # Ourasys - Enhanced Version -->

<h1 align="center">Ourasys</h1>
<div align="center">
  <p><em>Based on the original project <a href="https://github.com/ChatGPTNextWeb/ChatGPT-Next-Web">ChatGPTNextWeb</a>, an enhanced version</em></p>
  <p><strong>Branch Node: 2.12.3, focused on maintaining OpenAI type channels</strong></p>

  <p>
    <a href="#new-features">Features</a> •
    <a href="#environment-variables">Configuration</a> •
    <a href="#platform-setup">Deployment</a> •
    <a href="#roadmap">Roadmap</a>
  </p>
</div>

## Quick Start

### Docker Image

* DockerHub: `justma/chatgpt-next-chat:latest`
* GitHub: `ghcr.io/qabot-zh/chatgpt-next-chat:latest`

<a href="#platform-setup">Quick Deployment</a>

## New Features

### 🔍 User Experience Optimization

* **Model Selector Optimization**

  * Configurable model descriptions, supporting model search
  * Configurable model tags for quick classification and filtering
  * `@` trigger for model search and changes, immersive keyboard input experience
* **Quick Chat History Search**

  * Efficient search for past conversations
* **Pure Text File Upload**

  * Following the [DeepSeek official practice template](https://github.com/deepseek-ai/DeepSeek-R1?tab=readme-ov-file#official-prompts)
* **Custom Sidebar**

  * Supports HTML style customization
* **Pinned Messages in Sidebar**

  * Intuitive retention of important conversation history
* **Floating Information Bar**

  * Intuitive view of request load and supports quick editing
  * Access via: Settings → Personalization → Enable Floating Ball
* **Custom CSS**

  * Unlimited creativity, [custom theme experience](https://nextchat-theme.pages.dev)
  * Access via: Settings → Personalization → Custom CSS
* **Parameter Injection**

  * Supports setting/overriding request parameters through the front-end `parameter override` feature, flexibly adapting to personalized API functions (affects the entire conversation on the current device)
  * Supports injecting request parameters per `model name` through environment variables, fine-tuned adjustment of parameters (highest priority, global effect)

    * Common format: `"modelA:key1=val1;key2=val2,modelB:key3=val3"`, models separated by commas, parameters separated by semicolons
    * Supports exact and wildcard matching (e.g., `gpt-*`, `*-4`, `pre*suf`, `*` represents all models)

<div align="center">
  <img src="./docs/images/theme-demo.png" width="100%" alt="Color theme demo">
</div>

### 🔄 Convenient Synchronization and Backup

* **Cloud Backup** - Data synchronization without importing/exporting (requires integration with [file server project](https://github.com/QAbot-zh/go-file-server))

### 🤖 Application Feature Enhancements (Toolbox)

* **AI Model-based Chinese-English Translation**

* **AI Model-based OCR Functionality**

* **AI Model-based Prompt Enhancement Feature**

* **Text Area Enhancements**

  * **Smart Prompt Optimization**
  * **One-click Text Clearing in Input Area**
  * **Batch Text Replacement in Input Area**

### 🐍 Online Python Code Execution

* **One-click Python Code Execution** - Based on [Piston](https://github.com/engineer-man/piston) public service sandbox environment

  * Supports standard input (`stdin`) - Automatically detects `input()` calls and prompts for input
  * Smart code analysis - Detects code with no output statements and provides prompts
  * Security protection - Automatically detects and blocks dangerous operations (network requests, file operations, system calls)

### 🔒 Privacy and Security

* **Regex-based Privacy Masking** (Note: Information security for AI-based features is at your own discretion)

<img src="./docs/images/toolbox.gif"/>

### 📊 Interaction and Display Enhancements

* **Support for `details/summary` Tag Rendering** - Enhances page cleanliness and interactivity

<details>
  <summary>Click to view screenshots</summary>

  <div align="center">
    <img src="./docs/images/details%20tag-rendering.png" width="50%" alt="details tag rendering">
  </div>
</details>

* **Visualization of Thought Process** - Supports `<think>` tag and `reasoning_content` parameter

<details>
  <summary>Click to view screenshots</summary>

  <div align="center">
    <img src="./docs/images/thinking.png" width="100%" alt="Thinking process">
    <p align="center">Thinking...</p>
    <img src="./docs/images/think.png" width="100%" alt="Thought process completed">
    <p align="center">Thought process completed (with added thinking timer)</p>
  </div>
</details>

* **Response Token Statistics** - If the API does not include relevant usage, it's calculated using the GPT-3.5-turbo model encoder

<details>
  <summary>Click to view screenshots</summary>

  <div align="center">
    <img src="./docs/images/completions-stat.png" width="50%" alt="Token statistics">
  </div>
</details>

* **Quick Input Rules**

<img src="./docs/images/expansion-rules.gif"/>

* **Support for Uploading Artifacts and Chat Conversations to Cloudflare KV Space to Generate Shareable Pages**, where chat conversations retain their interactive properties. Please ensure privacy protection when sharing.

### Model Customization Feature Enhancements

* **OpenAI Type Front-end Configuration Support** - One-click to fetch available models (no longer updated, suggest using the more complete **Custom AI Provider** feature)

<details>
  <summary>Click to view screenshots</summary>

  <div align="center">
    <img src="./docs/images/getModels.png" width="50%" alt="Get models feature">
  </div>
</details>

* **Custom AI Providers** - Supports OpenAI/DeepSeek/SiliconFlow types

  * Multi-key configuration for a single channel
  * Key list view, key testing, balance checking
  * Channel-level total balance query
  * Remove invalid test keys
  * Fetch models, model testing
  * Configure model aliases and visual support
  * Supports configuration of chat completion paths
  * Data integration into store, supporting cloud backup

<details>
  <summary>Click to view screenshots</summary>

  <div align="center">
    <img src="./docs/images/customProvider_1.png" width="60%" alt="Custom provider config 1">
    <br><br>
    <img src="./docs/images/customProvider_2.png" width="60%" alt="Custom provider config 2">
    <br><br>
    <img src="./docs/images/customProvider_3.png" width="60%" alt="Custom provider config 3">
  </div>
</details>

### 🖼️ Image Hosting Feature (Optional)

* **⚠️ Warning: Enabling this feature increases response latency, not configured by default**
* Supports automatic uploading of base64 images from AI responses to image hosting services and converting to URLs
* Based on [cf-imgBed](https://cfbed.sanyue.de) image hosting service, requires related project deployment

## Environment Variables

### Core Configuration Variables

| Environment Variable Name | Description                                                              | Default Value            |
| ------------------------- | ------------------------------------------------------------------------ | ------------------------ |
| `CODE`                    | Authorization code, supports multiple codes separated by commas          | -                        |
| `OPENAI_API_KEY`          | **Required**. OpenAI API key, supports multiple keys separated by commas | -                        |
| `BASE_URL`                | Custom OpenAI API request base URL                                       | `https://api.openai.com` |
| `OPENAI_ORG_ID`           | Specify OpenAI Organization ID                                           | -                        |
| `HIDE_USER_API_KEY`       | Set to `1` to prevent users from entering their own API keys             | -                        |
| `DISABLE_GPT4`            | Set to `1` to disable GPT-4 and related advanced models                  | -                        |
| `ENABLE_BALANCE_QUERY`    | Set to `1` to allow users to query API balance                           | -                        |
| `DISABLE_FAST_LINK`       | Set to `1` to prevent parsing parameters via URL                         | -                        |

### Custom Display and Feature Variables

| Environment Variable Name | Description                                                                                                                          | Default Value |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------- |
| `CUSTOM_MODELS`           | List of custom models                                                                                                                | -             |
| `SIDEBAR_TITLE`           | Set sidebar title                                                                                                                    | -             |
| `SIDEBAR_SUBTITLE`        | Set sidebar subtitle, supports HTML parsing                                                                                          | -             |
| `SITE_TITLE`              | Set the website top title                                                                                                            | -             |
| `COMPRESS_MODEL`          | Set the model for title generation and history compression                                                                           | -             |
| `TEXT_PROCESS_MODEL`      | Set model for text tasks                                                                                                             | -             |
| `OCR_MODEL`               | Set OCR model                                                                                                                        | -             |
| `CUSTOM_HELLO`            | Custom greeting message, overrides `bot_hello`                                                                                       | -             |
| `UNAUTHORIZED_INFO`       | Custom error message, overrides default prompt                                                                                       | -             |
| `WHITE_WEBDEV_ENDPOINTS`  | Add allowed WebDAV service addresses                                                                                                 | -             |
| `DEFAULT_INPUT_TEMPLATE`  | Custom default template for user input preprocessing in settings                                                                     | -             |
| `VISION_MODELS`           | Set models with vision capabilities, separate multiple models with commas                                                            | -             |
| `ICON_POSITION`           | Set icon position for message functions, options: `UP`, `DOWN`, `BOTH`                                                               | `DOWN`        |
| `SELECT_LABELS`           | Set model selection tags, separate multiple labels with commas                                                                       | -             |
| `MODEL_PARAMS`            | Specify model injection parameters, models separated by commas, parameters separated by semicolons, supports wildcard matching (`*`) | -             |

### Artifacts/Export Upload to Cloudflare KV to Generate Shareable Link

| Environment Variable Name    | Description                                          | Default Value |
| ---------------------------- | ---------------------------------------------------- | ------------- |
| `CLOUDFLARE_ACCOUNT_ID`      | Cloudflare account ID                                | -             |
| `CLOUDFLARE_KV_NAMESPACE_ID` | KV space ID                                          | -             |
| `CLOUDFLARE_KV_API_KEY`      | Cloudflare token (requires KV operation permissions) | -             |
| `CLOUDFLARE_KV_TTL`          | KV data retention time (in seconds)                  | -             |

### Image Hosting Feature (Optional)

| Environment Variable Name  | Description                                                       | Default Value | Required                      |
| -------------------------- | ----------------------------------------------------------------- | ------------- | ----------------------------- |
| `IMG_UPLOAD_API_URL`       | Image hosting service API URL                                     | -             | Yes                           |
| `IMG_UPLOAD_AUTH_CODE`     | Image hosting service authentication code                         | -             | Depends on deployment service |
| `IMG_UPLOAD_CHANNEL`       | Upload channel (telegram, cfr2, s3)                               | -             | No                            |
| `IMG_UPLOAD_FOLDER`        | Upload directory classification                                   | -             | No                            |
| `IMG_UPLOAD_NAME_TYPE`     | File naming method (default, index, origin, short)                | -             | No                            |
| `IMG_UPLOAD_RETURN_FORMAT` | Return format (default, full) - returns full URL when set to full | -             | No                            |

### Piston Code Execution Feature (Optional)

| Environment Variable Name | Description                              | Default Value                            |
| ------------------------- | ---------------------------------------- | ---------------------------------------- |
| `PISTON_API_URL`          | Piston API service URL                   | `https://emkc.org/api/v2/piston/execute` |
| `PISTON_TIMEOUT`          | Code execution timeout (in milliseconds) | `10000`                                  |

### Configuration Example for Key Settings

#### `CUSTOM_MODELS`: Supports model descriptions through `< >`

<div align="center">
  <img src="./docs/images/model-description.png" width="60%" alt="Model description example">
</div>

#### `SIDEBAR_SUBTITLE`: Sidebar subtitle, supports HTML parsing

```html
<br>
<div style="line-height: 1.8;">
   <div>AI-Chat Demo</div>
   <div>Test sidebar HTML parsing</div>
   <a href="https://github.com/QAbot-zh/ChatGPT-Next-Web" 
      style="color: #1890ff;
               text-decoration: none;
               font-weight: 500;
               transition: all 0.3s ease;
               padding: 2px 4px;
               border-radius: 4px;
               background-color: rgba(24,144,255,0.1);">
      <span style="margin-bottom: 8px;">📦</span> GitHub Project
   </a>
</div>
```

<div align="center">
  <img src="./docs/images/demo.png" width="50%" alt="Sidebar demo">
</div>

#### `ICON_POSITION` Position Example

<div align="center">
  <img src="./docs/images/icon_position.png" width="50%" alt="Icon position demo">
</div>

#### `SELECT_LABELS`: Model filtering tags

<div align="center">
  <img src="./docs/images/select_labels.png" width="50%" alt="Model selection tags demo">
</div>

## Platform Setup

* Vercel Deployment: [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FQAbot-zh%2FChatGPT-Next-Web&env=OPENAI_API_KEY&env=CODE&project-name=chatgpt-next-web&repository-name=ChatGPT-Next-Web)

* [cf pages Deployment](./docs/cloudflare-pages-cn.md)

* serv00 Deployment
  Thanks to [Reno](https://linux.do/u/Reno) for the tutorial:
  [Zero-cost scalable AI chat platform setup, including file server](https://linux.do/t/topic/444807)

* [claw Deployment](https://console.run.claw.cloud/signin?link=4TLWOT0ZFPO3): Docker containerized deployment, quick operation

## Planned Features

* [x] Custom quick input rules
* [ ] Support for image, video generation, and other modalities
* [ ] Support for more model providers
* [ ] Load balancing for mixed model channels
* [ ] Plugin support
* [ ] MCP support
* [ ] Model competition and model combinations

## Acknowledgments

> Projects referenced for ideas or implementations (in no particular order):
>
> * [ChatGPTNextWeb-Langchain](https://github.com/Hk-Gosuto/ChatGPT-Next-Web-LangChain)
> * [ChatgptNextWeb-kiritoko](https://github.com/kiritoko1029/ChatGPT-Next-Web)
> * [ChatgptNextWeb-earlybird](https://github.com/Dogtiti/ChatGPT-Next-Web-EarlyBird)
> * [ChatgptNextWeb-X](https://github.com/Dakai/ChatGPT-Next-Web-X/tree/upload_doc)
> * [NeatChat](https://github.com/tianzhentech/NeatChat)

---

## LICENSE

[MIT](https://opensource.org/license/mit/)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=QAbot-zh/ChatGPT-Next-Web\&type=Date)](https://www.star-history.com/#QAbot-zh/ChatGPT-Next-Web&Date)

## Sponsorship

* User

  * [@XK3023](https://github.com/CXK3023)
