# Keep pages in step with GitHub

Write your docs as Markdown files in a GitHub repository, and let ReavPages turn them into pages. Or keep writing here, and hear when the code a page describes changes.

## Connect GitHub first

An owner or admin does this once.

1. Go to **Integrations** and open **GitHub**.
2. Select **Connect GitHub**.
3. On GitHub, choose which repositories we can read, and finish installing.

We only read your repositories. We never write to them.

## Follow a folder

Use this to keep all your docs on GitHub. Each folder becomes a section, and each Markdown file a page.

1. Open **Docs** and select **Tools → Import docs** at the bottom of the page list.
2. Choose **Follow a folder**.
3. Pick the **Repository** and **Branch**. Under **Folder**, pick where your docs are, or leave it empty for the whole repository.
4. Select **Continue** and check the sections it found.
5. Turn on **Publish changes straight away** if edits should reach your site without anyone pressing **Publish**.
6. Select the **Make … pages** button.

When you push a change, the pages follow:

- A **new file** becomes a new page.
- A **changed file** updates its page, and the old text stays in **History**.
- A **moved file** keeps its page.
- A **deleted file** takes its page off your site. The page stays in ReavPages as a draft.

Links from one file to another become links between the pages.

<Tip>
Pages come in the order of their file names, so start the names with numbers to change it: `01-install.md`, `02-first-steps.md`. For full control, add a `docs.json` like the ones Mintlify uses.
</Tip>

You edit these pages on GitHub, not here. To change that, go to **Integrations → GitHub** and select **Stop following**. The pages stay, and you can edit them here again.

## Follow one file

1. Open the page's **…** menu and select **Link to GitHub**.
2. Choose **Follow a file**.
3. Pick the **Repository**, **Branch** and **File**, then select **Link**.

The page now takes its title and text from that file.

## Watch your code

Use this for a page you write here, about code that changes.

1. Open the page's **…** menu and select **Link to GitHub**.
2. Choose **Watch code** and pick a file or folder.
3. Select **Link**.

When that code changes, the page says it may be out of date and shows you what changed. Update the page, or select **Still right** if it doesn't need it.

<Note>
Pictures next to a file load only when the repository is public.
</Note>
