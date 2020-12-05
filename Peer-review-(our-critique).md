### Source code

1. There is a lot of inline javascript in liikuva-kutsuva-kooli-plugin.php. Even though the same method is used in the rest of the project, a better practice would be to use separate .js files instead.
2. Some methods in the liikuva-kutsuva-kooli-plugin.php file are unused (koolitus_custom_column, koolitus_save_event_type_and_keyword, koolitus_save_event_info, koolitus_save_contact_info, export_to_csv, delete_registration)

### Installation
The local environment installation instructions were easy to follow and no problems occurred.

### Testing
3. Using the local environment, the event information is not displayed on added events' page (possible reason could be linked to #2).
4. Using the local environment, there is no registration form for added events (possible reason could be linked to #2).
    * The two aforementioned (#3 and #4) are although present in the live environment (for example here http://liikuma-kutsuva-kooli-koolitus.herokuapp.com/koolitus/test-koolitus/ ).
5. In the live environment the password input field for a protected event is only displayed on the protected event’s page (\~/koolitus/event), however in the local environment, the field is additionally displayed on the events (\~/koolitus) page.
6. Could not test if registration or registration cancellation works in local environment since could not register (#4).
7. Could not test if registration or registration cancellation is saved to the database in the live environment since no access to its database. The registration confirmation email was sent with the cancellation link.
8. In live environment, clicking on the “Laadi alla kõik registreeringud CSV formaadis” (export all registrations as csv format) or “Laadi alla CSV formaadis” (export current event’s registrations as csv format) redirected to a page but nothing was downloaded (could be that the user made for review had no privileges).

### Unrelated to requirements
9. There is no link from the main page to the events page in neither live nor local environments (http://localhost/liikuma-kutsuva-kooli-koolituskalender-koos-registreerimissuesteemiga/koolitus/ , http://liikuma-kutsuva-kooli-koolitus.herokuapp.com/koolitus/ ).
10. Entries feed (http://localhost/liikuma-kutsuva-kooli-koolituskalender-koos-registreerimissuesteemiga/feed/ or http://liikuma-kutsuva-kooli-koolitus.herokuapp.com/feed/ ) and comments feed (http://localhost/liikuma-kutsuva-kooli-koolituskalender-koos-registreerimissuesteemiga/comments/feed/ or http://liikuma-kutsuva-kooli-koolitus.herokuapp.com/comments/feed/ ) pages are in raw xml format.
11. Registration cancellation link page has not been implemented (Page not found).