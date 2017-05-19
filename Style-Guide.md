Tabs are fine for indentation  
One space after keywords like `if`
```java
if (condition)
```
One space (no newline) between brace and bracket
```java
int method() {
```
Name variables in snake_case because they're easier to read
```java
int some_variable;
```
Name constants with ALL_CAPS
```java
final int SOME_CONSTANT;
```
Additionally, use the constants that are in ALL_CAPS if you have a choice
```java
color = Color.WHITE;
```
Name methods in camelCase
```java
void someMethod()
```
Name classes in CamelCase as well, but with first letter capitalized
```java
class SomeClass
```

Spaces between math operators `+ * - / << >> & |`, but no extra spaces with `[] () <>` brackets
Also, use the parent interface when inializing things like lists or sets, and don't use explicit type arguments
```java
array[i] = method((i * 1337 + 420) / 69 - 12);
List<String> string_list = new ArrayList<>();
```

Dont declare arrays C-style
```java
int[] a = new int[4];
```
(not `int a[] = new int[4];`)

When declaring an array literal, place a space between the square bracket and first curly brace, but not inside the curly braces
```java
method(new int[] {1, 2, 3});
```
Use key bindings, not KeyListeners
```java
getInputMap().put(/* key */, "action");
getActionMap().put("action", new AbstractAction() { ... };
```

<!--- Sample class
```java
class Sampleclass {
    int sample_variable;
    private static final int SAMPLE_CONSTANT = 3;

    private static int sampleMethod(int i) {
        return SAMPLE_CONSTANT * i;
    }

    public static void main(String[] args) {
        int[] k = new int[3];
        k[1] = sampleMethod(420 + 49);
    }
}
```-->