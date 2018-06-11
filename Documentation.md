# Usage
After installation, use Import button on the Overview menu of 'Football' to load the teams and match schedules.

Verify the timezone offset on Settings-page. Any difference should reflect the difference in time between your servers' local time and Russian time. If this setting is incorrect then users may be able to make predictions after kickoff.

# Predictions
Create a post or page with the shortcode [football-predictor] to display an entry form. Other shortcodes are available to display prediction results and match results. See below for more details.

Users can only predict on matches that have not yet started. Once a match has started it is removed from the entry form preventing further predictions.

# Match Results
As each match is complete, use the Matches admin menu option to enter the goals scored and check the 'Match Finished' checkbox. The group tables and match results displayed by the shortcodes will be updated.

Once a team is confirmed as coming first or second in the group stage, edit the Matches to change the placeholder team to the team that has qualified to the next stage. For example, if Russia win Group A, edit Match Number 13 and change the team from 'WA' to 'Russia'.

# Points Calculations
Once a match has finished, enter the final score in the Matches tab and check the 'Match Finished' box. The displayed group tables will be updated with the latest team standings.

To update the users' prediction, select the match in the 'Predictions' menu and click 'Score Selected'. This updates the users' scores in the widget and on results tables.

Points are assigned according to the settings in the **Configure Scoring** tab.

NOTE - The bonus points are cumulative (added to the scores for exact, win and draw).

Therefore be aware that both the bonus goal and bonus goal difference points amounts will always be added to the points for a win because the goals and goal difference are the same. The bonus goal difference points are always added to a draw because the goal difference will match. Adjust the win and draw points appropriately if either of the bonus points are non-zero.

# Shortcodes
Use the following shortcodes to display a prediction form, match results, users' rankings.

### Prediction Form

You can display an entry form for predictions and the results of matches and predictions with the following shortcodes in a post or page.

[football-predictor]

Display an entry form for all the configured matches where the kickoff time is before the current date and time. The form will display a countdown to the next match deadline. Once the match kickoff time has passed the match will no longer be displayed and users cannot make predictions.

You may optionally supply the attribute stage=n where n is the stage id to limit the matches to a particular group.

To display matches sorted by kickoff time, rather than by each stage, use the attribute kickoff=true and optionally a limit, e.g. [football-predictor kickoff=true limit=5] to display the next 5 matches.

To remove the ability to predict penalties during the knockout stages use the attribute predict_penalties=0.

### Group Tables

[football-predictor tables=1 stage=n show_results=n]

Display the group tables with the match results once the match has finished and the results have been entered. You may optionally supply the attribute stage=n where n is the stage id to limit the matches to a particular group. You may optionally supply the attribute show_results=n where n = 0 or 1 to hide or show the match results below the group table.

### Match Results

[football-predictor results=1 stage=n team=n]

Display a table of match results. You may optionally supply the attribute stage=n where n is the stage id to limit the matches to a particular group or use attribute team=n where n is the team id to limit the matches to a particular team.

### Users Predictions

[football-predictor scores=n]

For each match ID, specified by n, display a table of every users' predictions and the points awarded. Note - users predictions will not be shown if the match kickoff time has not yet passed. This is to prevent users viewing each others predictions before the match has started.

Use the option [football-predictor scores=-1] to display all predictions for all matches in one table.

Optionally add the attribute highlight="css-styles" to add a CSS style to the table row of the currently logged in user. For example [football-predictor scores=1 highlight="background:red;font-weight:bold"].

### Logged in Users Predictions

[football-predictor user=1 show_total=n show_results=m]

For the currently logged in user display the list of predictions for that user. If n is non-zero then show the total points for this user at he foot of the table. If m is zero do not show match results against each prediction. Also available via the Widgets.

You may also display just the users total via [football-predictor show_total=1] without the table.

### Rankings

[football-predictor ranking=1 limit=999]

Display a summary of all the users' points as a ranking table. Optionally add the attribute highlight="css-styles" to add a CSS style to the table row of the currently logged in user. For example [football-predictor ranking=1 highlight="background:red;font-weight:bold"].

Also available via the Widgets.

# User Rankings Widget
The widget displays similar output to the shortcode [football-predictor ranking=1 limit=9999]

Drag and drop the widget to a sidebar and configure. Multiple instances of the widget, each configured separately, may be placed on a sidebar.

If not blank, the URL option adds a link to the full results page using the title below as the link text.

# User Predictions Widget
The widget displays the list of the currently logged in users' predictions similar in output to the shortcode [football-predictor user=1]

Drag and drop the widget to a sidebar and configure.