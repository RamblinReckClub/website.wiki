_Mac_
1. Install Github Desktop and PHPStorm (student version)
2. Install homebrew, then Git from homebrew (if needed)
3. Install PHP from homebrew (if needed)
4. Install and open MAMP
5. Create GitHub account (if needed)
6. Clone website repo
7. To configure local development environment: 

    a. Preferences > Languages & Frameworks > PHP > … > folder button on PHP executable > find php installation (should be /usr/bin/php) > Apply > OK > OK

    b. Edit Configurations > + > PHP Built-in web server > name: deploy > get environment variables from previous tech chair > Apply > OK

8. To configure database access: 

    a. in Browser: hosting.gatech.edu > plesk web admin > reckclub.org.gatech.edu > databases > scroll to reck_club > phpMyAdmin > Export > Settings: Quick > Go (file should be saved to Downloads as reck_club.sql)

    b. In PHP Storm: Database tab in top right > + button > Schema > name: reck_club > Execute > Right-click reck_club > run sql script > find/select reck_club.sql (tab should now populate with available tables under reck_club)

9. Hit Play button next to deploy in PHPStorm > Navigate to localhost:<port from deploy config>. Ensure you can log into points website and see data


_Windows_
1. Install Github Desktop and PHPStorm (student version)
2. Install Git from internet (if needed)
3. Install and open WAMP
4. Create GitHub account (if needed)
5. Clone website repo
6. To configure local development environment: 

    a. Preferences > Languages & Frameworks > PHP > … > folder button on PHP executable > find php installation (should be in C:/wamp64/) > Apply > OK > OK

    b. Edit Configurations > + > PHP Built-in web server > name: deploy > get environment variables from previous tech chair > Apply > OK

7. To configure database access: 

    a. in Browser: hosting.gatech.edu > plesk web admin > reckclub.org.gatech.edu > databases > scroll to reck_club > phpMyAdmin > Export > Settings: Quick > Go (file should be saved to Downloads as reck_club.sql)

    b. Find WAMPServer in bottom right control panel, open MySQL console, do “use reck_club; source <path to reck_club.sql>;” and let run. After finished, go back to PHPStorm, hit refresh button in database tab, tab should now populate with available tables under reck_club

8. Hit Play button next to deploy in PHPStorm > Navigate to localhost:<port from deploy config>. Ensure you can log into points website and see data
