# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:

- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf).

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

Add your response here...
`indexOf` and `findIndex` are both used to find the position (index) of something in an array, but they work in different ways.

`indexOf` is used when you are looking for an **exact value** in an array. It checks if the value exists and returns its index. If it doesn’t find it, it returns `-1`.

Example:

```js
const numbers = [1, 3, 5, 7];
const index = numbers.indexOf(5);
console.log(index); // 2
```

`findIndex` is more flexible because it uses a **function** to decide what you’re looking for. This is really useful when you’re working with **objects** or need to check a condition instead of an exact value.

Example:

```js
const users = [
  { name: 'Spongebob', age: 20 },
  { name: 'Patrick', age: 22 },
];

const index = users.findIndex((user) => user.name === 'Patrick');
console.log(index); // 1
```

I would use `indexOf` when I just need to find a simple value like a number or string. I would use `findIndex` when I’m working with objects or need more control over what I’m searching for.
