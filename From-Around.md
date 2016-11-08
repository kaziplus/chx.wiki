### MoveZeros
Write an algorithm that takes an array and moves all of the zeros to the end, preserving the order of the other elements.

```
moveZeros([false,1,0,1,2,0,1,3,"a"]) // returns[false,1,1,2,1,3,"a",0,0]
```

### Valid Braces
Write a function called `validBraces` that takes a string of braces, and determines if the order of the braces is valid. `validBraces` should return `true` if the string is valid, and `false` if it's invalid.

All input strings will be nonempty, and will only consist of open parentheses `'('` , closed parentheses `')'`, open brackets `'['`, closed brackets `']'`, open curly braces `'{'` and closed curly braces `'}'`.

What is considered Valid? A string of braces is considered valid if all braces are matched with the correct brace. 
For example:
`'(){}[]'` and `'([{}])'` would be considered valid, while `'(}'`, `'[(])'`, and `'[({})](]'` would be considered invalid.

Examples: 
```
validBraces( "(){}[]" ) => returns true 
validBraces( "(}" ) => returns false 
validBraces( "[(])" ) => returns false 
validBraces( "([{}])" ) => returns true 
```

### Palindrome Chain Length

Number is a palindrome if it is equal to the number with digits in reversed order. For example, `5, 44, 171, 4884` are palindromes and `43, 194, 4773` are not palindromes.

Write a method `palindrome_chain_length` which takes a positive number and returns the number of special steps needed to obtain a palindrome. The special step is: "reverse the digits, and add to the original number". If the resulting number is not a palindrome, repeat the procedure with the sum until the resulting number is a palindrome.

If the input number is already a palindrome, the number of steps is 0.

Input will always be a positive integer.

For example, start with 87:
```
  87 +   78 =  165
 165 +  561 =  726
 726 +  627 = 1353
1353 + 3531 = 4884
```
4884 is a palindrome and we needed 4 steps to obtain it, so `palindrome_chain_length(87) == 4`

### Luhn Algorithm

In this Challenge, you will implement [The Luhn Algorithm](https://en.wikipedia.org/wiki/Luhn_algorithm), which is used to help validate credit card numbers.

Given a positive integer of up to 16 digits, return `true` if it is a valid credit card number, and `false` if it is not.

Here is the algorithm:

(1) If there are an even number of digits, double every other digit starting with the first, and if there are an odd number of digits, double every other digit starting with the second. Another way to think about it is, from the right to left, double every other digit starting with the second to last digit.
```
1714 => [1*, 7, 1*, 4] => [2, 7, 2, 4]

12345 => [1, 2*, 3, 4*, 5] => [1, 4, 3, 8, 5]

891 => [8, 9*, 1] => [8, 18, 1]
```

(2) If a resulting doubled number is greater than 9, replace it with either the sum of it's own digits, or 9 subtracted from it.
```
[8, 18*, 1] => [8, (1+8), 1] => [8, 9, 1]

 (or)

 [8, 18*, 1] => [8, (18-9), 1] => [8, 9, 1]
```

(3) Sum all of the final digits
```
 [8, 9, 1] => 8+9+1 => 18
```

(4) Finally, take that sum and divide it by 10. If the remainder equals zero, the original credit card number is valid.
```
 18 (modulus) 10 => 8.  

 8 does not equal 0, so 891 is not a valid credit card number.
```


