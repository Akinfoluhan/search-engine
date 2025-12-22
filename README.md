# Wiki Search Engine

## Overview

A search engine takes a search phrase or keyword, finds relevant pages, ranks them, and displays results in an ordered list.

This project is a simplified, offline “wiki search engine” that searches through article metadata. It supports a basic keyword search and optional advanced filters to refine results. The project is built in three parts, progressively improving the search by preprocessing metadata into dictionaries for faster and cleaner searching.

## Article Metadata Format

All article metadata is provided by calling `wiki.article_metadata()`. It returns a 2D list where each row represents one article in the following order:

1. Title (string)
2. Author (string)
3. Timestamp (int, Unix/Epoch time)
4. Article length (int, number of characters)
5. Related keywords (list of strings)

Example row:

```text
['Spongebob - the legacy', 'Mr Jake', 1172208041, 5569, ['Spongebob', 'cartoon', 'pineapple', 'tv', 'sponge', 'nickelodean', 'legacy']]
```

## Project Breakdown

The project is divided into three main parts, each building on the previous one to create a more flexible and efficient search system.

### Part 1: Title-Based Search

The first part performs a simple search over article titles. A list of article titles is searched to check whether a user-provided keyword appears as part of a title.

### Part 2: Metadata-Based Search

The second part searches through the full article metadata. Instead of only checking titles, the search identifies relevant articles based on their associated keywords.

### Part 3: Preprocessed Search

The final part preprocesses the metadata into dictionaries. This reorganization allows searches to run more efficiently and supports advanced search options.

## Preprocessing

To support different types of searches, the project preprocesses article metadata into dictionaries. These preprocessing steps make later searches simpler and more efficient.

Two preprocessing functions are implemented:

### `title_to_info(metadata)`

This function processes the full metadata list into a dictionary that maps each article title to a dictionary containing:

- Author
- Timestamp
- Article length

This structure allows quick access to an article’s information using its title as the key.

### `keyword_to_titles(metadata)`

This function processes the metadata into a dictionary that maps each keyword to a list of article titles associated with that keyword. This enables fast keyword-based searching without repeatedly scanning the entire dataset.

## Basic Search

The basic search prompts the user for a keyword and returns a list of article titles related to that keyword.

An article is included in the results if the user-provided keyword is a case-sensitive match for one of the article’s related keywords. Partial matches and case-insensitive matches are not included.

If the user provides no input or no matching articles are found, the basic search returns an empty list.

The basic search is always executed first and serves as the foundation for any optional advanced searches.

## Advanced Search

After the basic search is performed, the user may optionally apply one advanced search filter to refine the results. If the user chooses not to apply an advanced search, the basic search results are returned as-is.

The available advanced search options are:

### Article Length

Filters results to articles whose length does not exceed a user-provided maximum number of characters.

### Key by Author

Returns a dictionary that groups articles by author. Each key is an author name, and the corresponding value is a list of article titles written by that author.

### Filter to Author

Filters results to only include articles written by a specific author provided by the user.

### Filter Out Keyword

Removes articles from the results that contain a user-provided keyword in their related keywords list.

### Articles from Year

Filters results to include only articles published in a specific year provided by the user.

### None

No advanced search is applied, and the basic search results are returned unchanged.

## Example Searches

### Basic Search Only

A basic search is performed without applying any advanced filters.

Example:

- Search keyword: soccer
- Advanced search option: None

Result:

```text
['Spain national beach soccer team', 'Will Johnson (soccer)', 'Steven Cohen (soccer)']
```

---

### Article Length Filter

Filters articles based on a maximum article length.

Example:

- Search keyword: soccer
- Maximum article length: 3000

Result:

```text
['Spain national beach soccer team', 'Steven Cohen (soccer)']
```

---

### Key by Author

Groups articles by their authors.

Example:

- Search keyword: dog

Result:

```text
{
'Pegship': ['Black dog (ghost)'],
'Mack Johnson': ['Mexican dog-faced bat'],
'Mr Jake': ['Dalmatian (dog)', 'Sun dog'],
'Jack Johnson': ['Guide dog']
}
```

---

### Filter to Author

Filters articles to include only those written by a specific author.

Example:

- Search keyword: dog
- Author: Mr Jake

Result:

```text
['Dalmatian (dog)', 'Sun dog']
```

---

### Filter Out Keyword

Removes articles containing a specified keyword.

Example:

- Search keyword: soccer
- Excluded keyword: beach

Result:

```text
['Will Johnson (soccer)', 'Steven Cohen (soccer)']
```

---

### Articles from Year

Filters articles based on publication year.

Example:

- Search keyword: soccer
- Year: 2008

Result:

```text
['Will Johnson (soccer)']
```

---

### No Results Found

If no articles match the search criteria, an empty result is returned.

Example:

- Search keyword: sunshine

Result:

```text
No articles found
```

---

## Features

- Offline search over wiki-style article metadata (title, author, timestamp, length, keywords)
- Preprocessing step that converts metadata into dictionaries for faster lookups
- Basic keyword search (case-sensitive keyword matching against an article’s related keywords)
- Optional advanced search modes:
  - Article length filter
  - Group results by author
  - Filter results to a single author
  - Filter out results containing an excluded keyword
  - Filter results by publication year
- Includes automated tests for core search and filtering functions

---

## Project Structure

```text
src/
├── search.py
├── wiki.py
├── constants.py

tests/
├── search_tests.py
├── search_tests_helper.py
```

---

## Tech Stack

- Language: Python
- Concepts:
  - Dictionaries + list processing (metadata preprocessing)
  - Filtering and grouping (author, year, keyword exclusion)
  - Functional decomposition (basic search + advanced search helpers)
  - Working with Unix timestamps (year-based filtering)
  - Automated testing (unittest + input mocking)

---

## Future Improvements

- Case-insensitive search option (toggle)
- Support for multi-keyword queries (AND/OR)
- Rank results (e.g., recency, keyword frequency, article length)
- Better formatted output for results (prettier display for grouped dictionaries)
- Add multiple advanced filters in one run (instead of choosing only one)
