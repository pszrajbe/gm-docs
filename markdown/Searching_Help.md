### Searching Help {#t111736 .heading3}

In addition to searching for the word or phrase that you want to find,
you can refine your search using wildcards (not available for web-based
Help), Boolean operators, nested expressions, similar-word matches,
previous results, or topic titles.

To search Help:

1.  In the navigation panel of the **Help** window, select the
    **Search** tab.

2.  Type the word or phrase you want to find. Searches are not case
    sensitive.

    - To search for words using wildcards, use a question mark (?) to
      replace a single character and an asterisk (\*) to replace one or
      more characters.

      ![Note](814458.png){#f814458 .alialloutputsgraphic height="18"
      width="13" vspace="0" hspace="0" align="bottom" border="0"} If you
      are using web-based Help, wildcards are not available; instead,
      just type part of the text for which you want to search.

    - To insert Boolean operators in your search, type or select one of
      the following from the drop-down list:
      - To search for two terms in the same topic, use AND.
      - To search for one or both terms in a topic, use OR.
      - To search for the first term without the second term, use NOT.
      - To search for both terms in the same topic within eight words of
        each other, use NEAR.

    - Group elements of your search using \"double quotes.\"

    ![Note](814458.png){#f814458_1 .alialloutputsgraphic height="18"
    width="13" vspace="0" hspace="0" align="bottom" border="0"} A search
    for merge feature returns topics containing the literal phrase
    \"merge feature\" and its grammatical variations, such as \"merging
    features.\" Without quotation marks, the search assumes the AND
    operator and finds topics containing both words, whether or not they
    appear as a phrase. A search for cable pull tension data model
    (*not* enclosed with double quotation marks in the search) finds
    topics that contain the phrase \"cable pull tension\" plus the word
    \"data\" and the word \"model.\"

3.  To find the word or phrase as well as variations of the word or
    phrase, check **Match similar words**.

4.  To create more complex search expressions, use parentheses to nest
    expressions.Expressions in parentheses are evaluated before the rest
    of the query. You cannot nest expressions more than five levels
    deep.

    ![Note](814458.png){#f814458_2 .alialloutputsgraphic height="18"
    width="13" vspace="0" hspace="0" align="bottom" border="0"} A search
    for feature AND ((instance OR class) NEAR component) either finds
    topics containing the term \"feature\" along with the terms
    \"instance\" and \"component\" close together, or the search finds
    topics containing \"feature\" along with the terms \"class\" and
    \"component\" close together.

5.  To search for words in topic titles only, check **Search titles
    only**.

6.  Click **List Topics**.

7.  To sort the topic list, click **Title**, **Location**, or **Rank**.

8.  Double-click the topic you want, or click it once and then click
    **Display**.The displayed topic automatically synchronizes with the
    table of contents.

9.  To remove the highlighting from a located topic, select **Options \>
    Refresh**, or press F5.

10. To refine a search to include just the last group of topics you
    searched, check **Search previous results**.

11. To locate the topic in the contents, click the **Contents** tab.

![Note](814458.png){#f814458_3 .alialloutputsgraphic height="18"
width="13" vspace="0" hspace="0" align="bottom" border="0"} You cannot
search for the following:

- Single letters.
- Partial words---unless you use wildcards (not available for web-based
  help) or the partial word is a root. For example, a search for
  \*componentview finds only topics ending with *componentview*, such as
  *SOURCECOMPONENTVIEW*. But a search for \*componentview\* finds many
  more topics, including those with strings such as
  *COMPONENTVIEWDEFINITION*.
- If the partial word is a root, the search may work if you have **Match
  similar words** checked. For example, a search for \"feat\" finds
  nothing, but a search for \"feature\" returns a long list of topics.
- Misspelled words.
- Punctuation marks, such as a comma (,), colon (:), semicolon (;), and
  hyphen (-). They are ignored in a search. Unless enclosed in quotes, a
  period (.) is treated as an OR operator. To search for a file name
  with an extension, for example, group the entire string in double
  quotes: \"filename.txt\".
- These reserved words: an, and, as, at, be, but, by, do, for, from,
  have, he, in, it, not, of, on, or, she, that, the, there, they, this,
  to, we, which, with, you.

To search within a single Help topic:

1.  With the topic that you want to search displayed, click the right
    pane (the content pane) of the **Help** window.
2.  Type CTRL+F.
3.  In the **Find** dialog box, type a word or phrase for which to
    search. It is not necessary to use quotation marks when searching
    for a phrase.The wildcards, Boolean operators, and so forth, cannot
    be used in this dialog box.
