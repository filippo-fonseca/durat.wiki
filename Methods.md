# Durat Methods

Durat allows you to incorporate a large amount of functionality to manipulate your text with ease. Here are the most common/most important methods that are able to be used with the Durat package:

## `findLength`
The `findLength` method is tremendously simple: it determines the amount of characters in a given string/piece of text.

### Tutorial
```ts
import Durat from "durat";

const durat = new Durat();

const getLength = () => {
  const userInput = document.getElementById("text-field");
  const find = durat.findLength(userInput);

  return find;
}


```

______________
## `readTime`
The `readTime` method in Durat allows you to identify how long it will take the average person to read a certain excerpt/string/piece of text.

### Tutorial
```ts
import Durat from "durat";

const durat = new Durat();

const getReadingTime = (input: string) => {
  const find = durat.readTime(input);

  return find
}
```