We reviewed [Nupuvere](https://github.com/mpeedosk/nupuvere) team.

#Code Review

- Well structured, minimally commented code. I liked that they even had referenced some of materials they had used from where they adapted the code. Also, the names of variables and functions were self-explanatory, which was nice. There were some places where camelCase and snake_case were simultaneously used.   

- The user account information is openly in UsersTableSeeders.php. Maybe it would be a good idea to not put the passwords in that form to the Github repository.

- The login and reset page doesn't look anything like the main page and there is a navigation button that doesn't do anything.

- In the login page there are weird fields with contents "test_first" and "test_last" (probably these should be in the fields for first name and last name)

- When one has completed a test correctly then it replies that it was right but the score still remains at 0

- When clicking on "peida" in the exercise menu, an error page is returned   

#Installation test

-Even with XAMPP being in the system, the on "composer install", it still gave me some issues that php-gd was missing and mbstring was missing even when having enabled both in the XAMPP .ini files. After changing the system variables for php version, I was able to get past that and from there there weren't any complications. The tests passed. 
- I would suggest adding specifically to enable php-gd and mbstring in the ini files 

#Acceptance test

When going through the functional requirements, the discrepancies that were had noticed, were with the following functionalities. 
- In the requirements, it says that users should be able to renew the password but the email with the reset link doesn't arrive. (UC15)
- The leaderboard doesn't work (UC19)
- Administrator can't change the pictures in the main page. (Func req. nr 24)
- The administrator can't see leaderboard (from leaderboard button one is directed to maintenance page for the main page (pealehe haldus)) (UC11) and with that UC10 (resetting the leaderboard) is not fulfilled because the leaderboard view doesn't emerge.
- There was no sign that admins would be able to export the exercise in XML format.
- Super-Administrator is not able to make new administrator accounts. The according button directs to the maintenance page for the main page.

The developing team had assured me that all of these requirements are to be implemented in the 4th iteration. All in all, it seems that the team has done a good job documenting their work and issues.

- On creating a new category as an administrator, the user can change the the ordering of different categories, it allows multiple categories to be in the same place and the number to be bigger then the number of categories (when deleting one category in the middle). 

