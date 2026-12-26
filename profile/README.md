# [![Aides](https://raw.githubusercontent.com/Aides-Project/.github/main/profile/aides.svg)](https://aides.dev/)

**Aides is an open-source personal AI agent built natively for macOS.** Your conversations, projects, and tools live in a workspace on your Mac. Choose a model and start chatting. Add components as you need them.

[**Explore Aides**](https://aides.dev/) · [Browse components](https://aides.dev/marketplace) · [View source](https://github.com/Aides-Project/aides-app)

## Start with a conversation

Say you run a book club. Ask Aides to draft a poll for next month’s book. You can do this in a new workspace with no components installed.

When the votes are in, install [Data Tools](https://aides.dev/marketplace/data-tools) and enable it in your book club [Area](https://aides.dev/docs/areas). In a chat with a local model, select **Inspect and convert data**, paste the vote totals, and ask for a shortlist.

> Check this CSV for errors. Keep books with at least 10 votes, highest first. Preview just the titles and vote counts.

You can stop at the preview. To save the shortlist as a new CSV, grant permission to create a file in the destination folder, confirm the save, and check the [operation receipt](https://aides.dev/docs/permissions).

## Your workspace, your choices

**Organize by Area.** Keep book club chats and reading notes separate from work projects. Install [Library](https://aides.dev/marketplace/library) once, then choose which collection it can search in each Area. Installation alone grants no access.

**Choose your models.** Run a [local or cloud model](https://aides.dev/docs/models) in the same workspace. Local models run on the host Mac, even when you connect from a [paired Mac](https://aides.dev/docs/devices). Cloud providers receive the content of each request you send them.

**Keep your data.** Update components individually or pause them in an Area. When you uninstall a component, its workspace datasets remain available for export.

## Build a component

Start with the [Writing template](https://github.com/Aides-Project/template-comp-repo). It uses a single **Skill** to edit a paragraph. Add a **Connector** for controlled operations, a **View** for a native page, or a **Widget** for a dashboard summary.

You can [develop, test, and package](https://aides.dev/developers) a component in its own repository. Release builds of Aides install components only from the signed official catalog.

## Contribute to Aides Project

| Repository | Where to start |
| --- | --- |
| [aides-app](https://github.com/Aides-Project/aides-app) | [Report an issue](https://github.com/Aides-Project/aides-app/issues) or work on the Mac app and App Server. |
| [components](https://github.com/Aides-Project/components) | Improve the specifications, SDK, validation, or packaging tools. |
| [comp-data-tools](https://github.com/Aides-Project/comp-data-tools) | Fork the component from the book club example or add a test case. |
| [website](https://github.com/Aides-Project/website) | Improve a guide, contribute a translation, or work on [aides.dev](https://aides.dev/). |
