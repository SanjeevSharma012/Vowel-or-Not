📝 Is Vowel Checker (Java)
📌 Problem Statement

Given a character c, check whether it is a vowel or not.

Vowels are:

a, e, i, o, u (both lowercase and uppercase)

Return:

"YES" if the character is a vowel
"NO" otherwise
🚀 Approach
Check if the character c matches any vowel (case insensitive)
If yes → return "YES"
Else → return "NO"
💻 Java Solution
class Solution {
    String isVowel(char c) {
        return "aeiouAEIOU".indexOf(c) != -1 ? "YES" : "NO";
    }
}
🔍 Explanation
"aeiouAEIOU".indexOf(c) checks if character exists in the string
Returns index if found, otherwise -1
If not -1, it's a vowel
⏱ Time Complexity
O(1) → Constant time check
🧠 Space Complexity
O(1) → No extra space used
✨ Example
Input	Output
a	YES
B	NO
O	YES
👨‍💻 Author

Sanjeev Sharma
