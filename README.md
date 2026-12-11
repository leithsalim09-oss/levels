# Levels

A daily-quest tracker for bulking: push-ups and squats as the strength quest, calories and protein as the nutrition quest. Static site, served by GitHub Pages. No server, no API key.

Progress (reps, XP, weigh-ins) is stored in the browser. Use Status, Settings, Download backup to keep a copy.

## Logging meals

Post a meal in chat. Claude estimates calories and protein and appends it to `meals.json`:

    {"id":"unique-id","date":"YYYY-MM-DD","name":"Meal name","kcal":650,"pro":50}

The Fuel tab loads `meals.json` on open and adds any new meals to that day. Deleting a meal in the app hides it on that device.

## Hosting

Settings, Pages, deploy from branch `main`, folder `/ (root)`. Needs a public repo on a free GitHub account, so keep only meal names and numbers in here.
