tell us:



    docment root:
    	
    	
        C:/xampp-8.1.6-0/projects/d22.puzzlum.org.1.test/public


    the full path to the file that calls `include` (getcwd):
    	
    	
        C:/xampp-8.1.6-0/projects/d22.puzzlum.org.1.test/public

    	
    the full path to the file you're trying to include:

    	
    	
        C:/xampp-8.1.6-0/projects/d22.puzzlum.org.1.test/d22-private/php/installer.php

    	
    the `include` line itself:

    	
        include_once(str_replace('\\','/',__DIR__.'/../d22-private/php/index.php'));


    and the error message you get:

    	
        	



Warning: include_once(C:\xampp-8.1.6-0\projects\d22.puzzlum.org.1.test\d22-private\php/../d22-private/php/error manager.php): Failed to open stream: No such file or directory in C:\xampp-8.1.6-0\projects\d22.puzzlum.org.1.test\d22-private\php\index.php on line 3

Warning: include_once(): Failed opening 'C:\xampp-8.1.6-0\projects\d22.puzzlum.org.1.test\d22-private\php/../d22-private/php/error manager.php' for inclusion (include_path='C:\xampp-8.1.6-0\php\PEAR') in C:\xampp-8.1.6-0\projects\d22.puzzlum.org.1.test\d22-private\php\index.php on line 3

Warning: include_once(C:\xampp-8.1.6-0\projects\d22.puzzlum.org.1.test\d22-private\php/../d22-private/php/installer.php): Failed to open stream: No such file or directory in C:\xampp-8.1.6-0\projects\d22.puzzlum.org.1.test\d22-private\php\index.php on line 4

Warning: include_once(): Failed opening 'C:\xampp-8.1.6-0\projects\d22.puzzlum.org.1.test\d22-private\php/../d22-private/php/installer.php' for inclusion (include_path='C:\xampp-8.1.6-0\php\PEAR') in C:\xampp-8.1.6-0\projects\d22.puzzlum.org.1.test\d22-private\php\index.php on line 4
