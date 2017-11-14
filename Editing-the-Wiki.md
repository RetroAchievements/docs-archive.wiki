## Markdown

Markdown is a lightweight, and easy to learn, markup language with plain text formatting syntax. It is designed so it can be converted to many other formats (such as HTML). In order to contribute with this wiki you must know at least the basics of markdown. Here is a good one-page reference: [http://commonmark.org/help/](http://commonmark.org/help/)

Moreover, this wiki needs to be written in a certain format in order to convert cleanly to the pretty static pages with [mkdocs](http://www.mkdocs.org/). The reason for this is mkdocs uses python markdown and github uses github flavoured markdown, so there are some minor issues of formatting that will need to be addressed.


### Headings

The headings (defined by `#`) should follow a natural progression of the hierarchy of the page contents. You cannot have two title headings otherwise they won't show up on the table of contents on the right side of the page

E.G.
```
# Title
## Main heading one
### Sub Heading one
### Sub heading two
## Main heading two
```
etc.


### Links

Links should follow this syntax

```
[Link](path to link)
```
If it is a link to another wiki page it should be a relative path:
```
[First Installation](First-Installation)
```
NOT
```
[First Installation](https://github.com/retropie/retropie-setup/wiki/First-Installation)
```


### Images

Links to images should follow the same syntax as the example below:

```
![Image](http://url/a.png) 
```

In order to host images for this documentation project, you can post them in [this issue thread here](https://github.com/RetroAchievements/docs/issues/1) and use the *github image hosting hack*.


### Code Blocks

Code blocks should be created with backticks: 1 set for inline code highlighting and 3 for code blocks

Inline code highlights:

`` `inline` ``

will render as:
`inline` 

Code blocks:


` ``` `

`code block`

` ``` ` 


will render as 
```
code block
```


### Bullets

If you are doing subnests on bullet points you need 4 spaces on the sub bullet, not two more explanation [HERE](https://pythonhosted.org/Markdown/#differences):

```
- Bullet one
    - Bullet sub
````
It should render like this:

- Bullet one
    - Bullet sub


### Numbering

Numbers will only order properly if in a listed sequence. If that sequence is broken by paragraphs then the numbering will restart.

Numbered lists are formatted as follows:
```
1. item 1
2. item 2
3. item 3
4. item 4
```
If they are not in a listed sequence then you can just label the numbers manually with:
```
Step 1.
Step 2.
Step 3.
```
etc. or you can just use bullet points if the numbers really aren't that important.


### Tables

A simple table looks like this:

```
First Header | Second Header | Third Header
------------ | ------------- | ------------
Content Cell | Content Cell  | Content Cell
Content Cell | Content Cell  | Content Cell
Content Cell | Content Cell  | Content Cell
```

It should render like this:

First Header | Second Header | Third Header
------------ | ------------- | ------------
Content Cell | Content Cell  | Content Cell
Content Cell | Content Cell  | Content Cell
Content Cell | Content Cell  | Content Cell

You can specify alignment for each column by adding colons to separator lines:

```
First Header | Second Header | Third Header
:----------- |:-------------:| -----------:
Left         | Center        | Right
Left         | Center        | Right
Left         | Center        | Right
```

Results:

First Header | Second Header | Third Header
:----------- |:-------------:| -----------:
Left         | Center        | Right
Left         | Center        | Right
Left         | Center        | Right



### Symbols/Emojis

Emojis are not supported with python markdown and should be avoided. Rather important text should be bolded or italicised

The following in github:
```
:exclamation:
```
renders to :exclamation:

but in the generated docs it will show
```
:exclamation:
```


This is a comment inside the `.md` file and isn't rendered:
```
[I CAN WRITE WHATEVER I WANT HERE!]: #
```
[I CAN WRITE WHATEVER I WANT HERE!]: #
