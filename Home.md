# Writing Urdu in LaTeX
We will use [overleaf](https://www.overleaf.com/) for this tutorial, but the same should apply to local LaTeX installations.

Summary:

1. Change Compiler to XeLaTeX or LuaLaTex
2. Upload a font that can display Urdu (e.g. Jameel Noori Nastaleeq - [Link to .ttf File](https://urdufonts.net/fonts/jameel-noori-nastaleeq-regular))
3. Use polyglossia library to typeset Urdu.

## 1. Change Compiler to XeLaTeX or LuaLaTex
pdfLaTeX and LaTeX can’t deal with unicode characters without going to extreme lengths which is not practical if you want to write more than a few letters of another language.

Although both LuaLaTeX and XeLaTeX should support Unicode, sometimes XeLaTeX may not work.

In Overleaf, you can do this by clicking “Menu” at the top left and then changing “Compiler” from the drop-down menu to LuaLaTeX.

## 2. Use Urdu Font
In Overleaf, you can upload the .ttf file of the Jameel Noori Nastaleeq font to your project. For ease of writing code, I have renamed it to nastaleeq.ttf.

If you have the font installed in your system, it is found in C:\Windows\Fonts in Windows, and /Library/Fonts in MacOS.

## 3. Typesetting
We will use the polyglossia library. This lets us set a primary language and one or more ‘other’ languages you want to use in your document. In the first example, we will set Urdu as the primary language.

As Urdu text needs to be a bit larger to read correctly, we will use [Scale=1.25] when loading the font for Urdu.

The following needs to be added at the beginning of the document, where all the packages are included.
* `\usepackage{polyglossia}`
* `\usepackage{fontspec}`
* `\setmainlanguage{english}`
* `\setotherlanguage{urdu}`
* `\newfontfamily\urdufont[Script=Arabic,Language=Urdu,Scale=1.0]{nastaleeq.ttf}`

Two ways to add the URDU text in the body of the latex document are as follows.
* In-between a sentence
> `\texturdu{جملے کے درمیان میں اردو الفاظ}`
* Specifying Urdu text within dedicated tags
> `\begin{urdu}`
> `ٹیگز کے درمیان لکھا گیا ہے۔`
> `\end{urdu}`
