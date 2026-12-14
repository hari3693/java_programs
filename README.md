# java_programs
java_programs
# Trainer's Session: Stop Memorizing Programs, Learn Patterns

After 20+ years of taking interviews, I can tell you that interviewers rarely ask the exact program you memorized. They take a known program and twist it. If you know the pattern underneath, the twist takes about 2 minutes.

**Rule of the day:** for every program, learn (1) the pattern, (2) the 3-4 twists, (3) the edge cases.

---

## Part 1: Core Java, 5 Patterns

### Pattern A: Walk the String / Two Pointers (Reverse String)

You can walk a string from the back, or use two pointers `i` (start) and `j` (end) and swap.

```java
char[] c = "Selenium".toCharArray();
int i = 0, j = c.length - 1;
while (i < j) {
    char t = c[i]; c[i] = c[j]; c[j] = t;
    i++; j--;
}
System.out.println(new String(c));
```

**Twists they'll ask:**

| Twist | What changes |
|---|---|
| Palindrome check | Compare `s.charAt(i)` with `s.charAt(j)` and return false on a mismatch. |
| Reverse each word | `split(" ")`, reverse each word, join back. |
| Reverse word order | `split(" ")`, loop the array from the end. |
| Reverse a number | `rev = rev*10 + n%10; n /= 10;` |
| Recursion | `rev(s.substring(1)) + s.charAt(0)`, with base case `s.isEmpty()`. |

```java
// "Java Selenium" -> "Selenium Java"
String[] words = "Java Selenium".split(" ");
StringBuilder sb = new StringBuilder();
for (int k = words.length - 1; k >= 0; k--) {
    sb.append(words[k]).append(" ");
}
System.out.println(sb.toString().trim());
```

**Edge cases:** null or empty string, multiple spaces (`split("\\s+")`).

---

### Pattern B: Frequency Map (the most important pattern in interviews)

The template is `map.put(key, map.getOrDefault(key, 0) + 1)`. Once you can write it from memory, **half of all string and array questions become the same program.**

**Twists using the same template:**

1. **First non-repeating character.** Use `LinkedHashMap` (keeps insertion order), then return the first entry with value 1.
```java
Map<Character, Integer> m = new LinkedHashMap<>();
for (char c : str.toCharArray()) m.put(c, m.getOrDefault(c, 0) + 1);
for (Map.Entry<Character, Integer> e : m.entrySet())
    if (e.getValue() == 1) { System.out.println(e.getKey()); break; }
```
2. **Highest occurring character.** Track the max while looping over the entries.
3. **Count vowels and consonants.** No map needed: `"aeiou".indexOf(ch) != -1`.
4. **Word frequency.** Same code, but `str.split(" ")` instead of `toCharArray()`.
5. **Print duplicates in order of appearance.** `LinkedHashMap` instead of `HashMap`.
6. **Java 8 style (if asked):**
```java
str.chars().mapToObj(c -> (char) c)
   .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
```

**Say this in the interview:** "HashMap doesn't guarantee order, so for ordered output I use LinkedHashMap." Interviewers love hearing that.

---

### Pattern C: Single-Pass Tracking Variables (Second Largest)

Instead of sorting, keep variables that remember the best values so far. Update them in the right order.

**Twist: third largest.** Add one more variable and shift values down, like a queue.
```java
int first = Integer.MIN_VALUE, second = Integer.MIN_VALUE, third = Integer.MIN_VALUE;
for (int n : nums) {
    if (n > first)                          { third = second; second = first; first = n; }
    else if (n > second && n != first)      { third = second; second = n; }
    else if (n > third && n != second && n != first) { third = n; }
}
```

**Other twists:**
- **Second smallest:** flip the comparisons and start from `Integer.MAX_VALUE`.
- **Largest and smallest together:** two variables, one loop.
- **All elements are the same or the array has only 1 element:** `secondLargest` stays `MIN_VALUE`, so check for that and print "No second largest".
- **Negative numbers:** that's why we start with `Integer.MIN_VALUE` and not `0`.
- **Sorting approach (if they allow it):** `Arrays.sort(a); a[a.length-2]` (fails with duplicates, so mention that).

---

### Pattern D: Uniqueness with Set (Remove Duplicates)

The key fact is that `set.add(x)` returns `false` if x already exists. That one line solves many problems.

```java
Set<Integer> seen = new HashSet<>();
Set<Integer> dups = new LinkedHashSet<>();
for (int x : arr) {
    if (!seen.add(x)) dups.add(x);   // find duplicates
}
```

**Twists:**
- **Print only duplicates:** the code above.
- **Print only unique (non-repeated) elements:** use the frequency map (Pattern B) and keep entries with count 1.
- **Remove duplicates without any collection (sorted array, in place):**
```java
int j = 0;
for (int i = 1; i < a.length; i++) {
    if (a[i] != a[j]) { j++; a[j] = a[i]; }
}
// new length = j + 1
```
- **Remove duplicate characters from a string:** `LinkedHashSet<Character>`, then build a string.
- **Java 8:** `Arrays.stream(arr).distinct().toArray()`
- **Set vs List difference:** be ready to answer this.

| Collection | Order | Duplicates |
|---|---|---|
| HashSet | No | No |
| LinkedHashSet | Insertion | No |
| TreeSet | Sorted | No |

---

### Pattern E: Compare Two Things by Normalizing (Anagram)

Normalize both inputs (lowercase, remove spaces), then compare. There are two ways to compare.

**Way 1:** sort both char arrays and use `Arrays.equals` (your document's version).

**Way 2 (better, O(n)):** a count array.
```java
int[] count = new int[26];
for (int i = 0; i < s1.length(); i++) {
    count[s1.charAt(i) - 'a']++;
    count[s2.charAt(i) - 'a']--;
}
for (int c : count) if (c != 0) return false;
return true;
```

**Twists:**
- **Pangram** (all 26 letters present): a boolean array or a `Set` of size 26.
- **Palindrome ignoring case and special chars:** `replaceAll("[^a-zA-Z0-9]", "")`, then Pattern A.
- **Group anagrams:** sort each word and use the sorted word as the HashMap key.

---

## Part 2: Selenium, One Universal Template

Every Selenium program is the same:

> **Wait → Locate → (Loop and match) → Act → Verify**

The twists only change *which wait*, *which locator*, and *what you do with the loop*.

### Wait twists
| Situation | Use |
|---|---|
| Element must be visible | `visibilityOfElementLocated` |
| About to click | `elementToBeClickable` |
| Loader/spinner should disappear | `invisibilityOfElementLocated` |
| Custom or flaky condition | `FluentWait` with `pollingEvery` and `ignoring(NoSuchElementException.class)` |

**Know the difference:** Implicit wait is global, Explicit wait is per condition, Fluent wait adds polling and ignored exceptions. Never mix implicit and explicit.

### Dropdown twists
- **Normal `<select>`:** `new Select(element).selectByVisibleText("India")`. Also `getOptions()` and `isMultiple()`.
- **Auto-suggest (not a select):** the loop-and-match code from your document.
- **Print all options sorted?** Collect the texts into a `List<String>`, copy it, `Collections.sort(copy)`, and compare with `equals`.

### Window twists
- Match by **title** (your document's code) or just "switch to the one that isn't parent".
- Switch to the **last opened window:** `new ArrayList<>(driver.getWindowHandles()).get(size-1)`.
- Selenium 4: `driver.switchTo().newWindow(WindowType.TAB)`.
- **Frames and alerts** are common companions: `switchTo().frame(...)`, then `defaultContent()` to come out. For alerts use `switchTo().alert().accept()`.

### Web table twists
Your code gets a value by a row name. Common twists:
```java
// Highest price in column 3
double max = 0;
for (WebElement row : rows) {
    String txt = row.findElement(By.xpath("./td[3]")).getText().replaceAll("[^0-9.]", "");
    max = Math.max(max, Double.parseDouble(txt));
}
```
- **Sum of a column:** `sum += value`.
- **Is the column sorted?** Compare a list with its sorted copy.
- **Count rows and columns:** `rows.size()` and `th` count.
- **Click the checkbox of a row where status = Active:** match the row text, then `row.findElement(By.xpath(".//input[@type='checkbox']")).click()`.

### Broken links twists
- Use the `HEAD` request for speed.
- They may ask you to **count** broken links, so add a counter.
- Only check links from the footer: scope the locator with `driver.findElement(By.id("footer")).findElements(By.tagName("a"))`.

### Flaky test handling twists
- **Stale element:** re-locate it inside the retry loop (your document's code does this), or use `ExpectedConditions.refreshed(...)`.
- **Screenshot on failure, the framework way:** a TestNG listener.
```java
public void onTestFailure(ITestResult result) {
    // get driver, take screenshot, name file with result.getName()
}
```
- **Retry failed tests:** implement `IRetryAnalyzer`.

---

## Your Interview Technique for Twisted Questions

1. **Repeat the problem back.** "So the input is an array with possible duplicates, and I return the third largest?"
2. **Name the pattern out loud.** "I'll use a frequency map."
3. **Ask or state the edge cases.** Null, empty, duplicates, negatives, case sensitivity.
4. **Write clean code with meaningful variable names.**
5. **Dry-run it** with a small input and give the complexity: "O(n) time, O(n) space."

If you blank out, write the brute-force version first and say "I can optimize this." A working basic solution beats a silent candidate.

---

## What to Do With Your Remaining Time

1. **First 60 min:** write Patterns A-E from scratch in an IDE with no autocomplete, including one twist each.
2. **Next 45 min:** write the Selenium template for waits, windows, and tables without looking.
3. **Next 30 min:** revise the OOP, TestNG order, and XPath axes checklist from your document.
4. **Last 30 min:** rest, and don't learn anything new.

Want me to start a twist drill? I'll give you a twisted question (for example, "find the first non-repeating character in a sentence ignoring spaces"), you write the code, and I'll review it like a real interviewer.
=====================================================================================================================



Twist 1: Reverse the order of words
Original question.
String input = "Java Selenium";
String[] words = input.split(" ");

StringBuilder sb = new StringBuilder();

for (int i = words.length - 1; i >= 0; i--) {
    sb.append(words[i]).append(" ");
}

System.out.println(sb.toString().trim());
Output:
Selenium Java

Twist 2: Reverse each word, but maintain word order
Input: Java Selenium
Output : avaJ muineleS
Solution:
String input = "Java Selenium";
String[] words = input.split(" ");

StringBuilder sb = new StringBuilder();

for (String word : words) {
    sb.append(new StringBuilder(word).reverse()).append(" ");
}

System.out.println(sb.toString().trim());

same program without using inbuild method reverse()
String input = "Java Selenium";
String[] words = input.split(" ");

StringBuilder sb = new StringBuilder();

for (String word : words) {
    for (int i = word.length() - 1; i >= 0; i--) {
        sb.append(word.charAt(i));
    }
    sb.append(" ");
}

System.out.println(sb.toString().trim());

Output:
avaJ muineleS

Solution:
Twist 3: Reverse the entire sentence character by character
Input:Java Selenium
Output : muineleS avaJ
String input = "Java Selenium";

StringBuilder sb = new StringBuilder(input);

System.out.println(sb.reverse());

without using the reverse();
String input = "Java Selenium";
StringBuilder sb = new StringBuilder();

for (int i = input.length() - 1; i >= 0; i--) {
    sb.append(input.charAt(i));
}

System.out.println(sb.toString());
Output:
muineleS avaJ

Remember the difference:
Question	Output
Reverse word order	Selenium Java
Reverse each word	avaJ muineleS
Reverse entire sentence	muineleS avaJ

Twist 4: Reverse word order AND reverse each word
Input:Java Selenium
Output : muineleS avaJ
Solution :
String input = "Java Selenium";
String[] words = input.split(" ");

StringBuilder result = new StringBuilder();

for (int i = words.length - 1; i >= 0; i--) {
    String word = words[i];
    for (int j = word.length() - 1; j >= 0; j--) {
        result.append(word.charAt(j));
    }
    result.append(" ");
}

System.out.println(result.toString().trim());
Output :
muineleS avaJ

2. Input-related twists
Interviewers frequently change the input to check whether your logic is flexible.
Twist 5: Three or more words
Input:
Java Python Selenium

Output:
Selenium Python Java

Your original logic works without modification.

Twist 6: Multiple spaces between words
Input:
Java    Python   Selenium

Expected output:
Selenium Python Java

What is the problem with your original program?
split(" ")

It splits at individual spaces and can create empty elements when multiple spaces appear.

Better solution:
String input = "Java    Python   Selenium";

String[] words = input.trim().split("\\s+");

StringBuilder sb = new StringBuilder();

for (int i = words.length - 1; i >= 0; i--) {
    sb.append(words[i]).append(" ");
}

System.out.println(sb.toString().trim());
Understand:
- " " splits at a single space.
- "\\s+" splits at one or more whitespace characters.

Twist 7: Leading and trailing spaces
Input:
   Java Selenium    

Expected output:
Selenium Java

Use:
String input = "   Java Selenium    ";

String[] words = input.trim().split("\\s+");

Twist 8: Sentence with punctuation
Input:
Java Selenium Testing!

Output:
Testing! Selenium Java

Your existing logic works. Punctuation remains attached to its word.

Twist 9: Repeated words
Input:
Java Python Java Selenium

Output:
Selenium Java Python Java

Your logic does not remove duplicates. It simply reverses their positions.

Twist 10: Single word
Input:
Selenium

Output:
Selenium

The loop executes once and produces the same word.

Twist 11: Empty string
Input:
String input = "";

Expected output:
(empty string)

A robust solution should handle this case without errors.

Twist 12: Null input
String input = null;

What happens?

Calling input.split(" ") throws a NullPointerException.

You should validate input before using string methods.

3. Logic-related interview twists
These questions test whether you understand every line of your code.
Interviewer's question	Correct explanation
Why use split()?	To separate a sentence into individual words.
Why use String array?	To store each word separately.
Why start from words.length - 1?	Array indexes start from zero.
Why use i >= 0?	To include the first word at index zero.
Why use i--?	To traverse the array backwards.
Why use StringBuilder?	To efficiently build the resulting string.
Why use append()?	To add each word to the result.
Why use trim()?	To remove the extra leading or trailing whitespace.
Can we use i > 0?	No. It skips the word at index zero.
What if we use i++?	The loop moves in the wrong direction and can access an invalid index.
What if we initialize i = words.length?	It causes ArrayIndexOutOfBoundsException on the first access.

4. Alternative ways to write the same program
An interviewer may say: "Can you solve this without using your original approach?"
Twist 13: Without StringBuilder
String input = "Java Selenium";
String[] words = input.split(" ");

String result = "";

for (int i = words.length - 1; i >= 0; i--) {
    result = result + words[i] + " ";
}

System.out.println(result.trim());

This works, but repeated String concatenation can create unnecessary objects.
Twist 14: Using Collections.reverse()
import java.util.*;

String input = "Java Selenium Python";

String[] words = input.split("\\s+");

List<String> list = Arrays.asList(words);

Collections.reverse(list);

System.out.println(String.join(" ", list));
Output:
Python Selenium Java


Twist 15: Using StringBuilder and insert()
String input = "Java Selenium Python";

String[] words = input.split(" ");

StringBuilder sb = new StringBuilder();

for (String word : words) {
    sb.insert(0, word + " ");
}

System.out.println(sb.toString().trim());
This also reverses word order. However, repeated insertion at the beginning can be less efficient for large inputs.
Twist 16: Without using split()
The interviewer may ask you to extract words manually using loops and character checks.

This requires a different approach using character traversal and identifying spaces. It is a more advanced variation.
5. Advanced questions interviewers may ask
Question	What you should know
What is the difference between String and StringBuilder?	String is immutable; StringBuilder is mutable.
Is StringBuilder thread-safe?	No. StringBuffer is synchronized.
What is the time complexity?	O(n) for the overall operation.
What is the space complexity?	O(n) for the array and output.
What happens with tabs and newlines?	"split(""\\s+"") handles common whitespace separators."
Does trim() remove spaces between words?	No. It removes whitespace at the beginning and end.
Difference between trim() and strip()?	strip() supports broader Unicode whitespace and is available from Java 11.
Does StringBuilder.reverse() reverse words?	No. It reverses characters.
Can you preserve multiple spaces exactly?	Yes, but you need additional logic to preserve separators.
Does the program change the original String?	No. Strings are immutable.

6. One improved version to remember for interviews
This version handles multiple spaces, leading/trailing whitespace and empty strings.
public class ReverseWords {

    public static void main(String[] args) {

        String input = "   Java   Selenium   Python  ";

        if (input == null || input.trim().isEmpty()) {
            System.out.println("");
            return;
        }

        String[] words = input.trim().split("\\s+");

        StringBuilder result = new StringBuilder();

        for (int i = words.length - 1; i >= 0; i--) {

            result.append(words[i]);

            if (i != 0) {
                result.append(" ");
            }
        }

        System.out.println(result);
    }
}
Output:
Python Selenium Java


Why is this version better?
1. Handles multiple spaces.
2. Handles leading and trailing spaces.
3. Handles empty input.
4. Doesn't add an unnecessary trailing space.
5. Works with any number of words.
Note: The null check is included as defensive validation. In a real method, decide whether null should return an empty string or throw an exception according to the requirements.
