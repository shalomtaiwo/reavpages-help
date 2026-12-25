# Make pages adapt to the reader

Readers say what they use once, like React or the Pro plan, and every page shows only the parts that fit them. They can also type something, like their project's name, and see it in your examples.

## Set up the choices

1. Open **Docs** and select **Tools → Reader choices** at the bottom of the page list.
2. Under **Choices**, add things readers pick from a list, such as **Framework** or **Plan**. Put the most common option first, because readers see that one until they choose.
3. Under **Values to fill in**, add things readers type, such as **Project name**, with an example.
4. Select **Save**.

## Show a part to some readers

1. On a page, type `/show` and choose **Show only for**.
2. Tick who it's for.
3. Write or paste the part inside the block.

Tick more than one option to show it to all of them. Tick options from two choices, such as **Vue** and **Pro**, and only readers who match both see it.

## Fill in a value

Type `{{` in your text or a code block and pick the value. Readers see your example until they type their own.

## What readers see

A small bar under the page's title shows the choices that page uses. What readers pick is kept in their browser and used on every page. Ask AI answers for their choice too.

## Choose for readers from your app

Your app often knows someone's plan already, so they don't have to pick it.

- **With a link:** add the choice to any docs address, such as `?plan=pro`.
- **With the help button:** add it to the script tag, such as `data-reader-plan="pro"`. Pages opened from Ask AI's answers use it, and so do the answers.

## In Markdown files

If your docs live on GitHub, write the same thing with tags. Use the names from **Reader choices**.

```markdown
<ShowFor framework="react, vue">

Only React and Vue readers see this.

</ShowFor>
```

<Warning>
This keeps pages short, but it doesn't keep anything secret. Every part is still in the page a browser loads. For private pages, set who can see them to **Internal**, or give your site a password.
</Warning>
