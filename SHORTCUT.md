# Check off habits from today's Reminders

An iPhone Shortcut can open this tracker with the names of the Reminders you finished today. The page checks those habits off and leaves every other check mark alone.

Use this address in the shortcut. Do not add a question mark of your own:

`https://sbamarco.github.io/habit-tracker/index.html`

Use the Safari tab or a Safari bookmark. Do not use the Home Screen icon. The shortcut opens Safari, and the Home Screen icon keeps a separate saved copy.

## Name each reminder so it matches

The page looks for a word in the title. Capital letters do not matter. A title that does not contain one of these words is skipped.

| If the title contains | It checks |
| --- | --- |
| meditat (as in meditation) | 5-10 min no-phone meditation when I wake up |
| bank | Check bank accounts |
| gym or workout | Gym / training |
| mission | 📜 Read mission statement |
| read | Read one page of a book |
| eating out, eat out, skip out, restaurant, or convenience | Skip eating out |
| clean or porn | Stay clean |
| sav (as in savings) or deposit | Put away $690-700, for that week's Wednesday |
| the full name of a habit you added in the Add tab | That added habit, if it is scheduled that day |

A title with "mission" in it always goes to Read mission statement, even though it also says "read". Habits you added yourself are checked next, when the title contains the habit's full name, for example a reminder named "Drink water" checks the added habit "Drink water".

One reminder should be about one habit. Put these reminders in one list, for example a list named Habits.

## Build the shortcut

1. Open the **Shortcuts** app.
2. Tap the **Shortcuts** tab at the bottom.
3. Tap **+** in the top right. A new empty shortcut opens.
4. Tap the shortcut name at the top and rename it to **Import Habits**. Tap **Done** on the keyboard.
5. Tap **Add Action**.
6. In the search box, type **Find Reminders**. Tap **Find Reminders**.
7. The action starts as "Find All Reminders". Tap **Add Filter**.
8. Tap **Is Completed**. Set it to **is** **true**.
9. Tap **+** (or **Add Filter**) again. Tap **Completion Date**. Set it to **is today**.
10. Tap **+** again. Tap **List**. Tap the list name and choose your habits list.
11. Leave the sort alone, and leave the limit on all reminders that match.
12. Tap **Add Action** again. Search **Get Name**. Tap **Get Name**. It should read **Get Name from Reminders**.
    If search only offers **Get Details of Reminders**, tap that, tap **Detail**, and choose **Name**.
13. Tap **Add Action**. Search **Combine Text**. Tap **Combine Text**.
14. Tap the separator (it may say **New Lines**). Choose **Custom**.
15. In the custom box, type one vertical bar: `|`
    To type it: tap **123**, then **#+=**. The `|` key is on that symbol keyboard.
16. If Combine Text does not already show the names, tap the text field and choose **Name** from the variables.
17. Tap **Add Action**. Search **URL Encode**. Tap **URL Encode**.
18. If it offers Encode or Decode, choose **Encode**. The input should be the **Combined Text**.
19. Tap **Add Action**. Search **Text**. Tap **Text**.
20. In the text box, type `https://sbamarco.github.io/habit-tracker/index.html?done=` and then, right after the `=`, tap the variable button and insert **Encoded Text**.
    It should look like: `https://sbamarco.github.io/habit-tracker/index.html?done=` followed by the Encoded Text variable.
    There should be only one `?`.
21. Tap **Add Action**. Search **Open URLs**. Tap **Open URLs**.
    The URL it opens should be the **Text** from the step above. If the field is empty, tap it and choose that Text.
22. Tap **Done**.

The first time you run it, tap **Allow** if iPhone asks Shortcuts to use Reminders.

## Try it once by hand

1. In the Reminders app, mark two or three habit reminders complete.
2. Open Shortcuts, tap **Import Habits**, and tap the run button.
3. Safari opens. A small line at the bottom says **Imported N from Reminders**. N is how many titles matched. Other reminders are ignored.
4. Matching habits are checked. Habits you did not finish stay unchecked. Running the shortcut again does not remove a check.

## Run it every night at 10 PM

1. Open **Shortcuts**.
2. Tap the **Automation** tab at the bottom.
3. Tap **+**, then **New Automation** (or **Create Personal Automation**).
4. Tap **Time of Day**.
5. Set the time to **10:00 PM**.
6. Set Repeat to **Daily**.
7. Tap **Next**.
8. Tap **Import Habits**.
9. Turn on **Run Immediately**.
    If you see **Ask Before Running** instead, turn that off. The shortcut then runs at 10 PM without waiting for a tap.
10. **Notify When Run** can stay on, so you see that it ran.
11. Tap **Done**.

At 10:00 PM the iPhone opens Safari and checks off the habits whose reminders you completed that day.

## Why this has to open in Safari

**Open URLs** opens Safari, not the icon on your Home Screen.

Checks are saved in the browser that has the page open. The Home Screen icon is a separate copy and does not share those checks. After this shortcut runs, look at the Safari tab or open the bookmark. The Home Screen icon will not show the checks the shortcut just added.
