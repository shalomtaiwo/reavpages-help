# Add the help button to your website

The help button sits in the corner of your website or app. Visitors use it to see what's new, send feedback and ask questions without leaving the page.

## Set it up

1. Go to **Settings → Help button**.
2. Under **What's inside**, choose the tabs: **What's new**, **Feedback** and **Ask AI**.
3. Under **How it looks**, set the text, colour and corner. The preview follows along.
4. Select **Save**.

## Put it on your website

Copy the line under **Put it on your website** and paste it into your site's code, just before `</body>`. It looks like this, with your own address in it:

```html
<script src="https://reavpages.com/embed.js" data-site="your-address" async></script>
```

You only do this once. Whatever you change in settings later shows up by itself.

Not the person who edits your website? Send them that line. It's all they need.

## Open it from your own button

Add this to any button or link on your site:

```html
<button data-reavpages-open="feedback">Give feedback</button>
```

Use `news`, `feedback` or `ask` to choose the tab. If you only want your own buttons, turn off **Show the round button**.

## If it doesn't show

- Check that the line is on the page, and that the address after `data-site` is yours.
- With every tab turned off, there's no button to show.
- If your whole site asks for a password, the button doesn't show your updates and ideas.
