```java
int words = 0;
int chars = 0;
while(in.hasNextLine())  {
String line = in.nextLine();
chars += line.length();
words += new StringTokenizer(line, " ,").countTokens();
}
```