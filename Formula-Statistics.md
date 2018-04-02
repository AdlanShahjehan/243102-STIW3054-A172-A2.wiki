```java
int words = 0;
int chars = 0;
while(in.hasNextLine())  {
String line = in.nextLine();
chars += line.length();
words += new StringTokenizer(line, " ,").countTokens();
}
```

https://stackoverflow.com/questions/15239371/counting-number-of-lines-words-and-characters-in-a-text-file