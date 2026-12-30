# 307 classic books by English level

A list of 307 classic books, graded by how hard the English is: 91 easy, 120 medium and 96 hard.

I made it because "is this book hard?" usually gets answered by reputation, and reputation is a bad guide. *Crime and Punishment* averages 13 words a sentence. *Sherlock Holmes* averages 17.

It may help if you teach English, run a book club, or want a first classic you can finish.

**[Open the full list](classics-by-english-level.csv)** (GitHub shows it as a table you can search. Shortest books first)

## Some famous ones

| Book | Author | Level | Words per sentence | Uncommon words per 100 | Hours to read |
|---|---|---|---|---|---|
| [Crime and Punishment](https://afsanareader.com/books/crime-and-punishment.html) | Fyodor Dostoevsky | Medium | 13 | 13 | 17.1 |
| [The Brothers Karamazov](https://afsanareader.com/books/the-brothers-karamazov.html) | Fyodor Dostoevsky | Hard | 14 | 13 | 29.4 |
| [The Adventures of Sherlock Holmes](https://afsanareader.com/books/the-adventures-of-sherlock-holmes.html) | Arthur Conan Doyle | Easy | 17 | 13 | 8.8 |
| [The Great Gatsby](https://afsanareader.com/books/the-great-gatsby.html) | F. Scott Fitzgerald | Medium | 15 | 14 | 4.1 |
| [Dracula](https://afsanareader.com/books/dracula.html) | Bram Stoker | Medium | 18 | 12 | 13.5 |
| [Pride and Prejudice](https://afsanareader.com/books/pride-and-prejudice.html) | Jane Austen | Medium | 21 | 13 | 10.7 |
| [A Tale of Two Cities](https://afsanareader.com/books/a-tale-of-two-cities.html) | Charles Dickens | Hard | 19 | 14 | 11.5 |
| [The Count of Monte Cristo](https://afsanareader.com/books/the-count-of-monte-cristo.html) | Alexandre Dumas | Medium | 19 | 15 | 38.7 |
| [Wuthering Heights](https://afsanareader.com/books/wuthering-heights.html) | Emily Brontë | Hard | 17 | 18 | 9.8 |
| [Jane Eyre](https://afsanareader.com/books/jane-eyre.html) | Charlotte Brontë | Medium | 20 | 17 | 15.7 |
| [Frankenstein](https://afsanareader.com/books/frankenstein.html) | Mary Shelley | Medium | 23 | 19 | 6.3 |
| [Moby Dick](https://afsanareader.com/books/moby-dick.html) | Herman Melville | Hard | 22 | 21 | 18.1 |

## Good places to start

Books marked easy, with short sentences and ordinary words.

| Book | Author | Level | Words per sentence | Uncommon words per 100 | Hours to read |
|---|---|---|---|---|---|
| [Winnie-the-Pooh](https://afsanareader.com/books/winnie-the-pooh.html) | A. A. Milne | Easy | 12 | 7 | 1.9 |
| [The Sun Also Rises](https://afsanareader.com/books/the-sun-also-rises.html) | Ernest Hemingway | Easy | 10 | 10 | 5.7 |
| [The Murder of Roger Ackroyd](https://afsanareader.com/books/the-murder-of-roger-ackroyd.html) | Agatha Christie | Easy | 11 | 12 | 5.9 |
| [My Man Jeeves](https://afsanareader.com/books/my-man-jeeves.html) | P. G. Wodehouse | Easy | 12 | 11 | 4.3 |
| [The Adventures of Pinocchio](https://afsanareader.com/books/the-adventures-of-pinocchio.html) | Carlo Collodi | Easy | 13 | 11 | 3.3 |
| [The Secret Adversary](https://afsanareader.com/books/the-secret-adversary.html) | Agatha Christie | Easy | 10 | 14 | 6.3 |
| [Through the Looking-Glass](https://afsanareader.com/books/through-the-looking-glass.html) | Lewis Carroll | Easy | 14 | 11 | 2.5 |
| [The Railway Children](https://afsanareader.com/books/the-railway-children.html) | E. Nesbit | Easy | 14 | 11 | 5.0 |
| [The Secret Garden](https://afsanareader.com/books/the-secret-garden.html) | Frances Hodgson Burnett | Easy | 14 | 11 | 6.8 |
| [Pollyanna](https://afsanareader.com/books/pollyanna.html) | Eleanor H. Porter | Easy | 13 | 12 | 4.8 |
| [The Garden Party and Other Stories](https://afsanareader.com/books/the-garden-party-and-other-stories.html) | Katherine Mansfield | Easy | 11 | 14 | 4.9 |
| [Anne of Avonlea](https://afsanareader.com/books/anne-of-avonlea.html) | L. M. Montgomery | Easy | 12 | 14 | 7.4 |
| [The Mysterious Affair at Styles](https://afsanareader.com/books/the-mysterious-affair-at-styles.html) | Agatha Christie | Easy | 11 | 14 | 4.8 |
| [Alice's Adventures in Wonderland](https://afsanareader.com/books/alices-adventures-in-wonderland.html) | Lewis Carroll | Easy | 16 | 10 | 2.2 |
| [O Pioneers!](https://afsanareader.com/books/o-pioneers.html) | Willa Cather | Easy | 14 | 12 | 4.7 |

## What's in the file

| Column | Meaning |
|---|---|
| `title`, `author` | |
| `year` | Year of the original work. A minus sign means BC. Ancient dates are approximate |
| `english_level` | Easy, Medium or Hard. A judgement, not a formula |
| `words` | Words in the whole text |
| `average_sentence_words` | Average words per sentence. Empty for plays and poems, because verse breaks the count |
| `uncommon_words_percent` | Share of words not on a list of about 2,500 everyday English words |
| `reading_hours_at_200_wpm` | Hours to read it at 200 words a minute |
| `gutenberg_id` | The Project Gutenberg edition that was measured |
| `page` | A page about the book: what makes it hard, and who it suits |

## How it was measured

- By a script, on the full text of the Project Gutenberg edition, without their licence text.
- For translated books, this measures that one translation. A newer one can be easier or harder.
- Names don't count as uncommon words, and endings like -ed and -ing are ignored.
- The everyday word list is small, so a word like "uncle" counts as uncommon. Use the number to compare books, not to guess how many words you won't know.

Language is only part of it. *The Trial* has simple words and still wears people out. So the level also considers things like old spelling, dialect, names and ideas, and you may disagree with some of them. If you do, open an issue and tell me why.

There's a longer write-up here: [Which classics are really hard to read?](https://afsanareader.com/books/which-classics-are-hard-to-read.html)

## Using it

The list is free to use, change and share under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit it with a link to [afsanareader.com](https://afsanareader.com/books/).

This covers the list, not the books. Most are out of copyright in the US, but some translations aren't, and the rules differ by country.

I also make [Afsana](https://afsanareader.com), a free Android reader that helps when a book gets hard.
