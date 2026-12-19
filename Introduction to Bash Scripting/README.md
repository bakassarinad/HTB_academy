# Conditional Execution

1. Question: Create an "If-Else" condition in the "For"-Loop of the "Exercise Script" that prints you the number of characters of the 35th generated value of the variable "var". Submit the number as the answer.

#!/bin/bash
# Count number of characters in a variable:
#     echo $variable | wc -m

# Variable to encode
var="nef892na9s1p9asn2aJs71nIsm"

for counter in {1..40}
do
        var=$(echo $var | base64)
done


Answer: 1197735

# Arguments, Variables, and Arrays

1. Question: Submit the echo statement that would print "www2.inlanefreight.com" when running the last "Arrays.sh" script.

Answer: echo ${domains[1]}