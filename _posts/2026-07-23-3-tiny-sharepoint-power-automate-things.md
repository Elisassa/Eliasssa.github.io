---
layout: post
title: "3 Tiny SharePoint + Power Automate Things That Broke My Flows"
date: 2026-07-23
---

Not every Power Automate failure comes from complicated logic. Sometimes it's a column name. Sometimes it's an empty date. Sometimes it's an error email that says "something failed" and nothing else.

Here are three small things that cost me far more time than they deserved.

---

## 1. 🏷️ The first name you type is the name forever

When you create a SharePoint column, you're not just picking a label. You're also creating its **internal name**, and the internal name is permanent.

Create a column called:

```
Next Check-in Date
```

and behind the scenes, SharePoint saves it as:

```
Next_x0020_Check_x002d_in_x0020_Date
```

The space became `_x0020_`. The hyphen became `_x002d_`. And that is what you'll be reading in Power Automate, Power Apps, expressions, and API calls. Forever.

Renaming the column later doesn't help. It only changes the *display* name, and the internal name never moves.

So now I do it in two steps:

1. Create the column as `NextCheckInDate`, with no spaces and no punctuation.
2. Then rename the display name to `Next Check-in Date`.

Users get the pretty name. Power Automate gets the clean one. Everyone is happy.

> 💡 **Tip:** to check a column's internal name, go to List settings, click the column, and look at the end of the URL after `Field=`.

Already stuck with a `_x0020_` monster? Renaming won't fix it. You'd need to create a new column, move the data over, and update everything that uses the old one. That is exactly why this "tiny" naming decision stops being tiny.

---

## 2. 📅 An empty date is not an empty string

I wanted to clear a SharePoint date column, so I passed:

```
''
```

Empty string, empty field. Seemed logical.

Power Automate:

```
String was not recognized as a valid DateTime.
```

Because an empty string is still a **string**: a piece of text with nothing inside. A date column doesn't want very short text. It wants a date, or *nothing at all*.

And "nothing at all" has a name:

```
null
```

One catch: `null` has to be entered as an **expression**. Type it straight into the field, and you may just save the four letters n-u-l-l as text.

- ❌ `''` is an empty box. Still text.
- ✅ `null` is no box at all. Exactly what an empty date column wants.

To humans, they both look like nothing. To Power Automate, they are completely different things.

---

## 3. 📬 "Something failed" may tell you almost nothing
 
A stakeholder received an email with the subject:
 
```
Sending reminder: Something failed
```
 
That was nearly all the information it contained. No flow name. No failed action. No error ID. No useful link.
 
This wasn't a custom notification someone forgot to fill in. It was a system-generated email from Power Automate, and that was everything the system chose to say.
 
I checked the flow I was working on. Every run was green.
 
So with nothing in the email to go on, I started thinking about what else might still be running in the background. In my case, there was an older flow that had once been connected to a SharePoint list that was later removed, which made it the most likely source of the notification.
 
I never fully confirmed it. The email was too vague for that. So I did the next best thing: turned the old flow off, double-checked the new flow's run history (all clear), and asked the stakeholder to keep an eye out for any further messages.
 
The answer so far: none. Not exactly proof, but I'll take it as a quiet yes.
 
And apparently I'm not alone. There's a [community thread](https://community.powerplatform.com/forums/thread/details/?threadid=395efeeb-32ab-f011-bbd3-000d3a1ecba3) about this exact "Sending reminder: Something failed" email, where even experienced Power Automate users couldn't trace where it was coming from.
 
Not a glamorous ending. But it taught me two things. An automatic failure email may give you almost nothing to trace. And when that happens, don't check only the newest version of a flow: old copies, deleted lists, and broken connections are all worth a look.
 
Sometimes the error message doesn't tell you what failed. It only tells you that something, somewhere, still exists.
 
---

---

## 🌰 Final thought

None of these involved complicated logic. That's exactly what made them so annoying.

But once you know what SharePoint and Power Automate are doing behind the scenes, the errors stop being mysterious. They become merely inconvenient.
