# Dimensions Station API

This is the API that is served automatically upon creation of a Dimension. It serves data on ongoing matches, tournaments and allows you to also directly control these matches and tournaments through the API.

Typically, the API will be served at `http://localhost:9000`. Watch your logs to see if this is not the case (it may be that 9000 is busy and the station is served at 9001 instead)

## Dimensions
Route: `/api/dimensions`
- `GET`: Returns all observed dimensions

Route: `/api/dimensions/:dimensionID`
- `GET`: Returns all data of the dimension instance with id `dimensionID`

## Matches
Route: `/api/dimensions/:dimensionID/match`
- `GET`: Retrieve all matches created and ran using `dimension.createMatch` or `dimension.runMatch` where `dimension` is the dimension instance with id `dimensionID`

Route: `/api/dimensions/:dimensionID/match/:matchID`
- `GET`: Retrieve all data of the match instance with id `matchID` in dimension with id `dimensionID`

Route: `/api/dimensions/:dimensionID/match/:matchID/results`
- `GET`: Retrieve the results of the match instance with id `matchID` in dimension with id `dimensionID`

Route: `/api/dimensions/:dimensionID/match/:matchID/run`
- `POST`: Runs the match with id `matchID` if it is finished, currently stopped, or not running at the moment

Route: `/api/dimensions/:dimensionID/match/:matchID/stop`
- `POST`: Stops the match with id `matchID` if it currently running


## Tournaments
Route: `/api/dimensions/:dimensionID/tournament`
- `GET`: Retrieve all tournaments created using `dimension.createTournament` where `dimension` is the dimension instance with id `dimensionID`

Route: `/api/dimensions/:dimensionID/tournament/:tournamentID`
- `GET`: Retrieve `status, state, competitors, name, configs` data fields of the tournament instance with id `tournamentID` in dimension with id `dimensionID`

Route: `/api/dimensions/:dimensionID/tournament/:tournamentID/matchQueue`
- `GET`: Retrieve the current matchQueue of the tournament instance with id `tournamnetID` as an array

Route: `/api/dimensions/:dimensionID/tournament/:tournamentID/matches`
- `GET`: Retrieve the ongoing matches of the tournament instance with id `tournamnetID` as an array of matches. The first element of each match is the match ID and the second element is the match data.

Route: `/api/dimensions/:dimensionID/tournament/:tournamentID/ranks`
- `GET`: Retrieves the current rankings and rank states of all competitors in the tournament instance with id `tournamentID`

Route: `/api/dimensions/:dimensionID/tournament/:tournamentID/run`
- `POST`: Runs the tournament with id `tournamentID` if it is not running at the moment

Route: `/api/dimensions/:dimensionID/tournament/:tournamentID/run`
- `POST`: Stops the tournament with id `tournamnetID` if it is currently running at the moment

