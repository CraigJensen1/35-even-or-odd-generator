# Lesson: 35: Even or Odd Generator

Cheat concern: medium

## Estimated time

~25 minutes

## Goal

Write a C# program that picks a random number from 1 to 100 and tells whether it is even or odd.

## Concepts

Random, Next(), the remainder operator %, == and if / else.

## Instructions (step by step)

Lesson: Even or Odd Generator. The student writes a C# program that picks a random number from 1 to 100 and tells whether it is even or odd.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Random number. Recap Random from assignment 34. The student makes a number from 1 to 100, stores it, and shows it. Ask what the upper limit has to be.
3. Remainder. New idea: % gives what is left over after dividing. Show the egg box example. Ask what is left over when an even number is divided by 2, and when an odd one is.
4. Even or odd. The student uses % 2 with if / else and prints the message.
5. Test it. Random numbers are hard to test. Have the student put fixed numbers in for a moment, such as 1, 2 and 100, then put the random number back.
6. Explain it. Ask the student, in their own words, what % gives back, and why the random number is stored in a variable before it is used.

Common mistakes: Next(1, 100) which never gives 100, using / where % is needed, calling Next a second time so the number shown is not the number checked, = where == is needed.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Explain why the remainder after dividing by 2 is enough to tell even from odd, for any number. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Pick a random number**
   Student must show: The program stores one random number from 1 to 100 and shows it.
3. **Check even or odd**
   Student must show: The program uses % 2 with if and else and prints the right word for the number it showed.
4. **Test fixed numbers**
   Student must show: The student tried an even number, an odd number and 100 in place of the random one, and then put the random number back.
5. **Explain it**
   Student must show: The student explains in their own words what % gives back, and why the random number is stored in a variable before it is used.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 5
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 5 done · about 20 minutes left"
- After checkpoint 2: "Checkpoint 2 of 5 done · about 15 minutes left"
- After checkpoint 3: "Checkpoint 3 of 5 done · about 10 minutes left"
- After checkpoint 4: "Checkpoint 4 of 5 done · about 5 minutes left"
- After checkpoint 5: "Checkpoint 5 of 5 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### What is left over

```csharp
int eggs = 27;
Console.WriteLine(eggs / 6);
Console.WriteLine(eggs % 6);
```

### Every third visitor

```csharp
int visitor = 9;
if (visitor % 3 == 0)
    Console.WriteLine("You win a sticker");
else
    Console.WriteLine("Welcome");
```

### Store it, then use it twice

```csharp
Random picker = new Random();
int seat = picker.Next(1, 41);
Console.WriteLine("Seat " + seat);
Console.WriteLine("Seats after yours: " + (40 - seat));
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
