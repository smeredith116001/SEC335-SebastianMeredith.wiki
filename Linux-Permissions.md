Commands I ran to find files

find / -perm -u=s -type f 2>/dev/null

find / -type f -perm /o=w 2>/dev/null

After the find put the directory you want to look in 