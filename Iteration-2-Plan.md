## Goal

In this iteration, the goals include add an end date feature for polls, improve the navigation and page layout, implementing useful methods so that views can query a poll using methods instead of testing attributes directly, externalize data for security, and implementing automate running of tests.

## Milestone

1. A poll question has an end date.
2. User can view the results without voting.

## Features

1. A poll question has an end date. Voting is not allowed after the end date.
2. Question has methods for is_published and can_vote with unit tests.
3. Improved Navigation: from any page a visitor can return to the polls list screen or view the results without voting.
4. The polls index allows visitors to navigate directly to the poll results page.
5. Improve formatting of the poll detail page and poll results page.
6. If a visitor enters the URL of an unpublished poll, they are redirected to the polls list page.
7. Sensitive configuration data is separated from code.
8. Automatic running of unit tests.

## Task
[Iteration 2 task](https://github.com/users/Pong50887/projects/1/views/12)

## Acceptance Criteria
1. Voting is only allowed during the poll's active period, from start to end date.
2. Navigation is smooth and UI enhancements are implemented.
3. Configuration settings are properly externalized.
4. All tests successfully pass.
