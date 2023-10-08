To avoid storing personal information about all users, we will not have a `users` table: all the relevant information about the user (username, display name and the elections they can participate in) are stored in their session and are fetched during the OAuth login process.

## Elections

As such, we will only need to store information about the elections themselves.  
Elections have two distinct periods: the candidacy period, where students can self-nominate or nominate another student to be a candidate in the election; and the voting period, where students can vote on the available candidates, or vote blank.

Furthermore, elections can tie, and therefore it must be possible to relaunch elections as a second round (or third, fourth, etc).

Finally, some degrees have degree-wide elections instead of an election per curricular year (e.g. PhD degrees).

As such, the system must store the following information about an election:

- Id (auto-increment)
- Academic Year (for archival purposes)
- Degree
- Curricular Year (can be null)
- Candidacy Period Start
- Candidacy Period End
- Voting Period Start
- Voting Period End
- Round

## Nominations

Since it is not possible to validate nominations automatically (by others; self-nominations can be validated), we must first store a list of the nominations that must be manually validated.

As such, the system must store the following information about a nomination:
- Election
- Username
- Display Name
- Valid

## Votes

Additionally, we must have a way to store votes. We are taking a simplistic approach and only storing a number of votes and the list of voters, which ensures anonymity (as long as there is more than 1 vote per election and we are not taking snapshots of the database during the election) and prevents duplicate voting.  
The database structure takes into account the possibility of introducing homomorphic encryption in the future, similar to Helios.

As such, the system must store information about votes in two different places.
First, the number of votes in each of the options (except for blank votes, which are not stored):
- Election
- Nomination
- Count

Second, those who voted:
- Election
- Username

Blank votes can be calculated by subtracting the total votes from the registered votes.

## User Degree Overrides

In certain situations, we might want to override the degrees given to a certain user or group of users.
Therefore, we must store a mapping between users and their degree and curricular year.
Additionally, we must link this to a specific academic year, so it gets automatically cleared every year.

- Username
- Academic Year
- Degree Id
- Curricular Year

When a user logs in, we add the degrees that are present in this table for the current year. If the user already has the overridden degree but with a different curricular year, we keep the overridden year.

## Admin Data

Finally, we have to store admin data, most concretely the usernames of the users who have access to the back-office:
- Username
- Added Date (not really needed; just for UI purposes)