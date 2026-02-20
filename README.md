# Bash-Day1-Assignment


1. echo "Task1" > results.txt
grep "bash" /etc/passwd >> results.txt

output:
tail results.txt

2. echo "Task2" >> results.txt
sed '5d' /etc/passwd >> results.txt

output:
cat -n /etc/passwd | sed '5d'

3. echo "Task3" >> results.txt
sed 's/bash/bourne-again/g' /etc/passwd >> results.txt

output:
grep "bourne-again" results.txt


4. echo "Task4" >> results.txt
awk -F: '{print $5}' /etc/passwd >> results.txt

output:
awk -F: '{print $5}' /etc/passwd

5. echo "Task5" >> results.txt
awk -F: '$4>100 {print $1,$3,$5}' /etc/passwd >> results.txt

output:
awk -F: '$4>100 {print $1,$3,$5}' /etc/passwd

6. echo "Task6" >> results.txt
awk 'NR>=10 && NR<=20 {print NR, $0}' /etc/passwd >> results.txt

output:
awk 'NR>=10 && NR<=20' /etc/passwd

7. echo "Task7" >> results.txt
awk -F: '{sum+=$4} END {print sum}' /etc/passwd >> results.txt

output:
awk -F: '{sum+=$4} END {print sum}' /etc/passwd
