
# Sample import from a table
LOAD DATA INFILE '/var/lib/mysql-files/users.csv' IGNORE 
    INTO TABLE `users` 
    FIELDS TERMINATED BY ','
    OPTIONALLY ENCLOSED BY '\"'
    LINES TERMINATED BY '\n' 
    SET created_at = str_to_date(@created_at, '%d/%m/%Y');

