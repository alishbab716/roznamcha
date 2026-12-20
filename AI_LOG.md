# AI log

This file is part of your submission from week 5. Add one entry for each time AI helped you in a way that mattered: it wrote code you kept, it explained something you were stuck on, or it gave you an answer that turned out to be wrong.

Your teacher grades this log for honesty and for what you noticed, not for its length. "AI wrote this and I fixed two bugs" is a good entry. If you didn't use AI for a week's work, write that under the week's heading.

Copy the five lines below for each entry, and fill them in.

## Week 5

Entry 1 is required this week. Step 8 of the handout tells you what to do.

### Entry 1: two solutions, compared

- - **The prompt (or a summary of it):** I asked AI for two ways to open the add entry screen in TODO 6.
- **What the AI produced:** Solution 1 was Navigator.push with MaterialPageRoute. Solution 2 was a named route with onGenerateRoute.
- **What was wrong or missing, and how I found it:** Solution 2 needed extra setup in main.dart, which we do not have. I found it by checking main.dart.
- **What I changed:** I kept Solution 1 because it is simple and works with our code, and I did not use Solution 2.
- **One thing I learned:** For a small app, direct Navigator.push is easier than setting up named routes.

### Entry 2: the save button in TODO 7

- *The prompt (or a summary of it):* I asked why my _save code showed a red line under Entry(.
- *What the AI produced:* It told me to open entry.dart and check the real field names.
- *What was wrong or missing, and how I found it:* I used text: but the model uses body:. I found it by opening entry.dart.
- *What I changed:* I changed text: to body: and _textController to _bodyController.
- *One thing I learned:* I should always check the model file for the exact field names before using them.

## Week 6

### Entry 1: the switch in TODO 6
- **What I asked:** How to write the switch expression in TODO 6 that turns each DioExceptionType into a message.
- **What AI gave me:** A switch with one case for connectionError, one shared case for connectionTimeout and receiveTimeout, one for badResponse showing the status code, and a default case.
- **What I kept:** The whole switch, including the status code in the badResponse message.
- **What I changed or rejected:** Nothing in the code, I only fixed the indentation with the formatter.
- **How I checked it:** I ran flutter test test/weather_api_test.dart and flutter analyze, and both passed.