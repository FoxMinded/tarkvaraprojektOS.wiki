#Code Review

Pull the code from the source code repository, build it and analyze the source code. List the bugs you found, design issues, antipatterns, inefficient code

#Installation test

-Even with XAMPP being in the system, the on "composer install", it still gave me some issues that php-gd was missing and mbstring was missing even when having enabled both in the XAMPP .ini files. After changing the system variables for php version, I was able to  get past that and from there there weren't any complications. The testing passed. 
- I would suggest adding specifically to enable php-gd and mbstring in the ini files 

#Acceptance test

Taking requirements into account, check the functionality of the application and verify whether it corresponds to the requirements. Make sure what features are supposed to work in the version you are conducting tests upon, you might need to communicate with the reviewed team for this