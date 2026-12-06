# 1. Heading and Paragraph

## 1.1 Heading

- 1st way to make heading > "#(space)(text) , ##, ###, ..."   
Eg . **# Heading 1**

- 2nd way to make heading > " Write any heading and put "====" under that heading for heading lvl 1 and " --- " for heading lvl 2

Heading level 1  
**================**

Heading level 2  
**----------------**  

<h3>1.1.1 HTML syntax of Heading</h3>  

- `<h1>Heading</h1>`
- `<h2>Heading</h2>`

## 1.2 Paragraph  
- Skip the line for paragraph in normal markdown

### 1.2.1 HTML syntax of paragraph  

- `<p>"text"</p>`


# 2. Skipping Line 

## 2.1 For normal markdown 
- by using two space at the end of the sentence (or)
- by using this ( \ ) at the end of the sentence  

## 2.2 HTML syntax
- `<p> The first line <br />`
- This is the second line.`</p>`


# 3. Emphasis
- **Bold Text**  
can be written as ** text **\
__(or)__ can be also written as __ text __  (two underscores/star)   
- <strong>HTML</strong> - syntax is `<strong>"text"</strong>` ( without space around the letters) 


- *Italic*  
can be written as * text *  
_(or)_ can be written as _ text _ (one underscore/star)  
- <em>HTML</em> - syntax is `<em>"text"</em>` ( winthout space around the letters)  


- ***Bold and Italic*** (three undescore / star in total)  
can be written as `***text***`  
___(or)___ written as `___text___`  
__*(or)*__ wirtten as `__*text*__`  
**_(or)_** written as `**_text_**`  

- <strong><em>HTML</em></strong> syntax is  
`<strong><em>"text"</em></strong>`  
( without spaces aroudn letters)  

# 4. Blockquotes
> This quote is from other website.  

- You can write the blockquote with a >    

<blockquote>
<p>HTML syntax is -</p>
</blockquote>  

- `<blockquote>`  
`<p>`"text"`</p>`  
`</blockquote>`

### 4.1 Blockquotes with multiple Paragraphs  

> "First quote"
>
> "Second quote"

- as long as you want the sentence to describe as quote use this ( > ) even for the skipped lines.  

- For HTML syntax :  

<blockquote><code>
&lt;blockquote&gt;</p>
<p>&lt;p&gt;"text"&lt;/p&gt;</p>
&lt;/blockquote&gt;
</code></blockquote>

### 4.2 Nested Blockquotes  

> This is the first quote
>
>>This is the nested one

- use >> this if you want to put other quote under a quote.

- For HTML syntax :
<blockquote><code>
&lt;blockquote&gt;
<p>
<p>&lt;p&gt;"text"&lt;/p&gt;</p>
    <blockquote><code>&lt;blockquote&gt;</p>
    <p>&lt;p&gt;"text"&lt;/p&gt;</p>
    &lt;/blockquote&gt;</code></blockquote>
    <p>
<p>&lt;p&gt;"text"&lt;/p&gt;</p>
&lt;/blockquote&gt;
</code></blockquote>

### 4.3 Blockquote with other elements  
- The way I used above.

# 5. List

- Number of the list should start with one ( but the numbers doesn't have to be in order)
1. Examples 1
3. Example 2
9. Example 3
1. Example 4

4. Example 5

- HTML syntax :

<code><ol><li>&lt;ol&gt;</li><li>&lt;li&gt;"Example 1"&lt;/li&gt;</li><li>&lt;li&gt;"Example 2"&lt;/li&gt;</li><li>&lt;/ol&gt;</li></ol></code>

### 5.1 Nesting list Items
- four spaces or one tab under a number you want to make a list 

1. Example 1
2. Example 2  
    1. Example 3
    4. Example 4
8. Example 5


- HTML syntax :
<code><ol><li>&lt;ol&gt;</li><li>&lt;li&gt;"Example 1"&lt;/li&gt;</li><ol><li>&lt;ol&gt;</li><li>&lt;li&gt;"Example 2"&lt;/li&gt;</li><li>&lt;/ol&gt;</li></ol><li>&lt;li&gt;"Example 1"&lt;/li&gt;</li><li>&lt;/ol&gt;</li></ol></code>


### 5.2 Unordered List
Meaning - list without number list
Use ( - ) , ( * ) or ( + ) to creat the list

- `-`Example 2
* `*`Example 2
+ `+`Example 3

HTML syntax :
<ul>
<li>&lt;ul&gt;</li>
<li>&lt;li&gt;Example 1&lt;/li&gt;</li>
<li>&lt;/ul&gt;</li>
</ul>

### 5.3 Adding elements in Lists
 * `*` Fist line
 * `*` Second line

    (Tab)Another separated sentence.

* `*` Third line

HTML syantax :
<ul>
<li><p>&lt;/ul&gt;
<li><p>&lt;li&gt;&lt;p&gt;First sentence&lt;/p&gt;&lt;/li&gt;</p></li>
<li><p>&lt;li&gt;&lt;p&gt;Second sentence&lt;/p&gt;&lt;/li&gt;</p></li>
    <p>&lt;p&gt; Another reparated sentence. &lt;/p&gt;</p></li>
<li><p>&lt;li&gt;&lt;p&gt;Third sentence&lt;/p&gt;&lt;/li&gt;</p></li>
<li><p>&lt;/ul&gt;</p></li>
</ul>

### 5.4 Defination Lists

Markdown syntax : add ( : plus 'space') on the line you want to creat defination lists 

HTML syntax :

```
<dl>
    <dt>First line</dt>
    <dd> First defination list </dd>
    <dd> Second defination list </dd>
    <dt>Second line</dt>
    <dd> First defination list </dd>
</dl>
```

Example preview:
<dl>
    <dt>First line</dt>
    <dd> First defination list </dd>
    <dd> Second defination list </dd>
    <dt>Second line</dt>
    <dd> First defination list </dd>
</dl>

### 5.5 Task Lists

Markdown syntax:

```
Daily tasks :
- [x] First chore
- [ ] Second chore
- [ ] Third chore
```

Example preview:

Daily tasks :
- [x] First chore
- [ ] Second chore
- [ ] Third chore

# 6. Code

Markdown syntax : `` `code` ``

HTML syntax : &lt;code&gt; text &lt;/code&gt;

### 7.1 Code Blocks

Markdown format : skip one line and eight space or two tabs

1. First line
2. Second line  

        <html>
            <head>
                <title>Test</title>
            </head>

3. Final line

HTML syntax : 

<pre><code><ol><li><p>&lt;ol&gt;
<li><p>&lt;li&gt;&lt;p&gt;First Line&lt;/p&gt;&lt;/li&gt;</p></li><li><p>&lt;li&gt;&lt;p&gt;Second Line&lt;/p&gt;</p><code>&lt;code&gt;
    &amp;lt;<strong>html</strong>&amp;gt;
    &amp;lt;<strong>head</strong>&amp;gt;
        &amp;lt;<strong>title</strong>&amp;gt; Test
    &amp;lt;<strong>/tile</strong>&amp;gt;
    &amp;lt;<strong>/head</strong>&amp;gt;
&lt;/code&gt;</code>
<li><p>&lt;li&gt;&lt;p&gt; Final Line &lt;/p&gt;&lt;/li&gt;</p></li><li><p>&lt;/ol&gt;</p></li></ol></code></pre>

# 7. Horizontal Rules

Markdown syntax : *** (or) --- (or) ___  
___

Html syantax : `<hr />`

<hr />

# 8. Links

Markdown sytnax : `[The name of the Link](Link)"Tell where the link goes"`

HTML syntax : <code>&lt;a href="link" title="tell where the link goes" &gt;The name of link&lt;/a&gt;</code>

Example : <a href="https://plus.unsplash.com/premium_photo-1682308359145-a9b0139e2404?q=80&w=1243&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D" title="to upsplash">Cloud</a>

### 8.1 URLs AND Email Address

Markdown syntax : ` < > `  

HTML syntax : `<a href="Link">Same Link(or)name you want to represent link URL</a>`

Example <a href="https://github.com/Thet-Htar-Swe25/C-programming">Maries' Github</a>

### 8.2 Images
Markdown syntax : ![(alt text) Describe what the image shows](image's link)

:Alt text will be shown as the text label only in pdf file 

![Cloud](https://plus.unsplash.com/premium_photo-1682308359145-a9b0139e2404?q=80&w=1243&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D)

HTML syntax :  

<code>&lt;img src="Image's link" alt="Image Defination"/&gt;</code>  

### 8.3 Formatting Links

use thoese ` ** ** ` or `* *` before adn after the brackets and parentheses

HTML syntax :
`<strong> <a href="Link">Link representation name </a> </strong>`

Example :  <a href="https://github.com/Thet-Htar-Swe25/C-programming"> Maries Github </a>

### 8.4 Automatic URL Linking

Markdown processors automatically turn the URL into links. 

Examples :  https://github.com/Thet-Htar-Swe25/C-programming

### 8.5 Disabling Automatic URL Linking

just use either this ( ``` ` ` ``` ) or this ( ```<code> .... </code>```) for HTML  , if you want to disable the linking. 

# 9. Escaping Characters

Markdown syntax : Add backslash( \\ ) infront of the character  

HTML syntax : `<p>* Text </p>`  

Character you can excape with ( \\ )-  
`\ * _ {} [] () # + - . ! |` ` ` ` 

### 9.1 Excaping characters for others

for  
( | ) is (&#124)\
(< and >) is (`&lt; and &gt;`)\
(`&`) is (`&amp;`)

# 10. Table

- Three or more ( --- ) to separate header from the contenet and ( | ) to separate each row

```
| Header 1 | Header 2 |
| -------- | -------- |
| Text 1   | Text 2   |
| Text 3   | Text 4   |
```
Markdown example :
| Header 1 | Header 2 |
| -------- | -------- |
| Text 1| Text 2|
| Text 3| Text 4|


HTML syntax :

```
<table>
    <thead>
        <tr class="header">
            <th>Header 1</th>
            <th>Header 2</th>
        </tr>
    </thead>
    <tbody>
        <tr class="odd">
            <td>Text 1</td>
            <td>Text 2</td>
        </tr>
        <tr class="even">
            <td>Text 3</td>
            <td>Text 4</td>
        </tr>
    </tbody>
</table>
```

HTML example :
<table>
    <thead>
        <tr class="header">
            <th>Header 1</th>
            <th>Header 2</th>
        </tr>
    </thead>
    <tbody>
        <tr class="odd">
            <td>Text 1</td>
            <td>Text 2</td>
        </tr>
        <tr class="even">
            <td>Text 3</td>
            <td>Text 4</td>
        </tr>
    </tbody>
</table>

# 11. Alignment

- Alignment make the text stick to the left or right or stay in the middle 

Markdown syntax:

```
| Header 1 | Header 2 | Header 3 |
|:--- |:---:|---:|
|Text 1|Text 2|Text 3|
```

Markdown example:

| Header 1 | Header 2 | Header 3 |
|:--- |:---:|---:|
|Text 1|Text 2|Text 3|  

HTML syntax:

```
<table>
    <thead>
        <tr class="header">
            <th style="text-align: left;">Header 1</th>
            <th style="text-align: center;">Header 2</th>
            <th style="text-align: right;">Header 3</th>
        </tr>
    </thead>
    <tbody>
        <tr class="odd">
            <td style="text-align: left;">Text 1</td>
            <td style="text-align: center;">Text 2</td>
            <td style="text-align: right;">Text 3</td>
        </tr>
        <tr class="even">
            <td style="text-align: left;">Text 4</td>
            <td style="text-align: center;">Text 5</td>
            <td style="text-align: right;">Text 6</td>
        </tr>
    </tbody>
</table>
```

HTML example:

<table>
    <thead>
        <tr class="header">
            <th style="text-align: left;">Header 1</th>
            <th style="text-align: center;">Header 2</th>
            <th style="text-align: right;">Header 3</th>
        </tr>
    </thead>
    <tbody>
        <tr class="odd">
            <td style="text-align: left;">Text 1</td>
            <td style="text-align: center;">Text 2</td>
            <td style="text-align: right;">Text 3</td>
        </tr>
        <tr class="even">
            <td style="text-align: left;">Text 4</td>
            <td style="text-align: center;">Text 5</td>
            <td style="text-align: right;">Text 6</td>
        </tr>
    </tbody>
</table>

# 12. Syntax Highlight
- need to mention the name of the language after opened code fence

markdown syntax:
````
```c
int main(void) { return 0; }
```
````

 example:
```c
int main(void) { return 0; }
```

HTML syntax:
```
<pre><code class="language-c">
int main(void) { return 0; }
</code></pre>
```

# 13. Footnotes

Markdown syntax:

```
There are two type of charged particles [^1].

[^1]: positive charged and negative charged.
```
Example:  
There are two type of charged particles [^1].

[^1]: positive charged and negative charged.

HTML syntax:

```
<p>There are two type of charged particles <a href="#fn1" class="foornote-ref" id="fnre\f1"><sup>1<sup></a></p>

<section class="footnotes">
<hr />
    <ol>
    <li id="fn1">
        <p>positive charged and negative charged <a href="#fnref1"class=\"footnote-back">&#8617;&#xFE0E;</a></p>
    </li>
    </ol>
</section>
```

Example preview output:
<p>There are two type of charged particles <a href="#fn1" class="foornote-ref" id="fnre\f1"><sup>1<sup></a></p>

<section class="footnotes">
<hr />
<ol>
 <li id="fn1">
 <p>positive charged and negative charged <a href="#fnref1"class=\"footnote-back">&#8617;&#xFE0E;</a></p>
 </li>
</ol>
</section>

# 14. Heading IDs

Markdown syntax : ``` ### Heading {#custom-id}```

HTML syntax : ``` <h3 id="custom-id">My Great Heading</h3>```

### 14.1 Link to Heading IDs

Markdown syntax : ```[Heading IDs](#heading-ids)```

HTML syntax : ``` <a href="Heading-ids">Heading IDs</a> ```

Example:
### My Markdown notes
.\
.\
.\
.\
.\
Go to [the notes about footnotes](#13-footnotes)

# 15. Strikethrough

Markdown syntaX : ```This ~~word~~ is removed```

HTML syntax : ```This <del>word</del> is removed.```

Example preview :  
This <del>word</del> is removed.

