εγκαθιστούμε πρώτα την βιβλιοθήκη php-pear.

Στην συνέχεια εκτελούμε pecl install oauth. Αν μας βγάλει πρόβλημα με το μήνυμα "configure: error: Couldn't find pcre.h, try installing the libpcre development/headers package", τότε εφόσον είμαστε σε ubuntu, εκτελούμε apt-get install libpcre3-dev. Στην συνέχεια ξαναπροσπαθούμε pecl install oauth.

Αφού γίνει η εγκατάσταση του πακέτου, μετά πρέπει να δηλώσουμε το module στην php, extension=oauth.so. Στην συνέχεια γίνεται επανεκκίνηση ανάλογα με την αρχιτεκτονική του  php-fpm ή του apache2
