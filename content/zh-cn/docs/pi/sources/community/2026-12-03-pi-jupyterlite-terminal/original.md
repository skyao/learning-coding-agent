来源：https://notebook.link/blog/pi-coding-agent
取文：2026-12-15，直接下载

[Pi](https://pi.dev) is a minimal coding agent for the terminal. It reads and edits files, runs shell commands, and keeps its sessions as plain files.

Pi is now available in the JupyterLite terminal of [Notebook.link](https://notebook.link). It runs entirely in the web browser, next to your notebooks, without any server or container to set up. Just open a terminal and type `pi`:

[视频：Pi 在 Notebook.link 的 JupyterLite 终端中运行](https://notebook.link/blog/img/Blog/pi-coding-agent/pi-terminal.mp4)

## Working with Notebooks

Pi works on the files of the project, which the terminal shows under `/drive`. It comes with the usual tools of a coding agent, plus a few tools specific to JupyterLab:

- `read`, `write`, `edit`, `ls`, `find` and `grep` to work with files
- `bash` to run commands in the shell of the JupyterLite terminal
- `discover_commands` and `execute_command` to drive JupyterLab: create notebooks, edit and run cells, open files and more

Since the kernels also run in the browser, Pi runs code through them. When Pi changes a cell, the notebook shows the change as a diff, which you can accept or reject.

## Driving JupyterLab

The same JupyterLab commands give Pi access to the rest of the interface, from the theme to the layout of the panels:

[视频：Pi 通过 JupyterLab 命令操作界面](https://notebook.link/blog/img/Blog/pi-coding-agent/pi-drives-lab.mp4)

Pi asks before it writes or edits a file, runs a shell command, or runs a JupyterLab command listed in the **Commands requiring approval** setting. For each request, you can answer:

- **Yes**, for this call only
- **Yes, and do not ask again**, for this tool (or this JupyterLab command) until the end of the session
- **No**, which stops the run so you can tell Pi what to do instead

## Getting Started

To use Pi on Notebook.link:

1. Configure the [AI Assistant add-on](https://notebook.link/docs/advanced-features/ai-assistant) with the API key of a provider, for example OpenRouter, Anthropic, OpenAI or Mistral AI
2. Turn on **AI Assistant** in the **Add-ons** section of your project
3. Open the project, then open a **Terminal** from the launcher and type `pi`
4. Run `/model` to select one of the models of your providers

There is no need to enter an API key in the terminal, as Pi uses the providers of the add-on directly.

Your API key also stays out of JupyterLite. The JupyterLite page only has a placeholder, and Notebook.link adds the key to the requests outside of it. So neither Pi nor the code running in the kernels can read your key.

## Commands, Models and Sessions

Pi in the browser has the same interface as Pi in a terminal on your computer, with its commands, model selection and thinking levels. Type `/` to list the commands:

[视频：Pi 在浏览器终端中的命令与模型选择界面](https://notebook.link/blog/img/Blog/pi-coding-agent/pi-commands.mp4)

Pi saves its sessions and settings as files in the `.pi/agent` folder of the project. Run `pi -c` to continue the most recent session, or `pi -r` to select a session to resume.

Pi also reads `AGENTS.md` files, and the skills in `.agents/skills` and `.pi/skills`, as it does on your computer. This makes it possible to share instructions and skills for the agent together with the notebooks of a project. Before it loads the `.pi` and `.agents` folders of a project, Pi asks whether you trust it.

## How It Works

Pi is written in TypeScript, and usually runs with Node.js. The [jupyter-ai-pi-lite](https://github.com/jupyter-ai-contrib/jupyter-ai-pi-lite) project runs it in the browser instead, on top of the [JupyterLite terminal](https://github.com/jupyterlite/terminal) and its [cockle](https://github.com/jupyterlite/cockle) shell.

The `pi` command shows the interactive interface of Pi itself, and keeps the agent loop of Pi: context compaction, skills, prompt templates, steering and follow-up messages. The file tools of Pi work on the JupyterLab files, and its `bash` tool runs commands in cockle.

The project builds on [jupyter-ai-lite](https://github.com/jupyterlab/jupyter-ai-lite), which provides the building blocks for AI agents running in the browser with Jupyter.

## Current Limitations

This is still experimental, and some things work differently than on your computer:

- The shell of the JupyterLite terminal has no Python or Node.js. Pi runs Python code through notebooks and kernels instead.
- Shell commands run one at a time, and show their output when they end.
- Pi extensions and packages from files do not load in the browser.
- The browser keeps some shortcuts such as `Ctrl+T`, `Ctrl+N` and `Ctrl+W`. Outside of macOS, Pi uses `Alt` shortcuts for them instead.

## Pi in Your Own JupyterLite Site

Pi is not specific to Notebook.link. To add the `pi` command to your own JupyterLite site, install the following package in the build environment:

```
pip install jupyter-ai-pi-lite-terminal
```

Then enable the terminal in the `jupyter-lite.json` file:

```
{  
  "jupyter-lite-schema-version": 0,  
  "jupyter-config-data": {  
    "terminalsAvailable": true  
  }  
}
```

In a plain JupyterLite site, run `/login` in Pi to add an API key. The key is then stored in the browser. Check out the [documentation](https://github.com/jupyter-ai-contrib/jupyter-ai-pi-lite/blob/main/docs/index.md) for more details.

## Try It

Open a project on [Notebook.link](https://notebook.link), turn on the AI Assistant add-on, open a terminal and type `pi`!

Feedback, issues and pull requests are welcome on the [jupyter-ai-pi-lite repository](https://github.com/jupyter-ai-contrib/jupyter-ai-pi-lite).

## Acknowledgments

Many thanks to Mario Zechner and the contributors of [Pi](https://github.com/earendil-works/pi) for creating such a nice coding agent.

Thanks to Ian Thomas for the JupyterLite terminal and cockle, which make it possible to run Pi in the browser. Thanks to Duc Trung Le for the integration of Pi in Notebook.link, and to Nicolas Brichet for contributing to jupyter-ai-pi-lite and jupyter-ai-lite. 💛
