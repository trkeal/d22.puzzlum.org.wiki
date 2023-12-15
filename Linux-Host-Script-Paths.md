tell us:

    the full path to the file that calls `include`:
        /home/vicelaibach/public_html/d22.puzzlum.org
    the full path to the file you're trying to include:
        /home/vicelaibach/public_html/d22-private/php/installer.php
    the `include` line itself:
        include_once(str_replace('\','/',__DIR__.'/../d22-private/php/index.php'));
    and the error message you get:


Warning: include_once(/home/vicelaibach/public_html/d22-private/php/../d22-private/php/error manager.php): Failed to open stream: No such file or directory in /home/vicelaibach/public_html/d22-private/php/index.php on line 3

Warning: include_once(): Failed opening '/home/vicelaibach/public_html/d22-private/php/../d22-private/php/error manager.php' for inclusion (include_path='.:/opt/alt/php81/usr/share/pear:/opt/alt/php81/usr/share/php:/usr/share/pear:/usr/share/php') in /home/vicelaibach/public_html/d22-private/php/index.php on line 3

Warning: include_once(/home/vicelaibach/public_html/d22-private/php/../d22-private/php/installer.php): Failed to open stream: No such file or directory in /home/vicelaibach/public_html/d22-private/php/index.php on line 4

Warning: include_once(): Failed opening '/home/vicelaibach/public_html/d22-private/php/../d22-private/php/installer.php' for inclusion (include_path='.:/opt/alt/php81/usr/share/pear:/opt/alt/php81/usr/share/php:/usr/share/pear:/usr/share/php') in /home/vicelaibach/public_html/d22-private/php/index.php on line 4