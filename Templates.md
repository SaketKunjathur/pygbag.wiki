# In this chapter you will learn about templates in pygbag
So, you might be wondering that how will the players play your game if your window looks so small and the console takes up so much of place. To fix this, you can change the layout of the webpage using templates.

## Using other templates
So currently, pygbag uses the default template which u might wanna change, for that there are 2 ways you can try
### 1. Using the in-built templates
For that u can use the following command<br>
`pygbag --template window-template.tmpl folder_name`<br>
this would now use the window-template which is prebuilt in pygbag and this template would clear everything except the window, from the webpage and align your game window to the top right corner.

### 2. Installing a template and customizing it
For this u can go to the static folder in the [pygbag repo](https://github.com/pmp-p/pygbag/tree/main/static) and from there install one of the templates and then you can use the following command:<br>
`pygbag --template template-name.tmpl test`<br>
replace template-name with the name you gave to the .tmpl file and running tht would port your game to web with your desired template
<br><br>
Using the second approach would be better and also recommended, as in this approach, you can customize the template as per your choice and test out how would they look.(ps. the files are basically html files with internal styling and  internal javascript scripting)
>NOTE: Almost all line are important, so please think a lot before deleting a line which might seem important, cause even one important line could break the whole thing

>Let's go to the next tutorial!!
* Next: Project Setup
* Previous: Web Testing