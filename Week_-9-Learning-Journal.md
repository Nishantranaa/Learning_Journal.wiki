Week 9 Lecture - 

During this weeks class I learnt on the fundamentals of SAAS.

First read on SAAS was very helpful to build my knowledge - https://sass-lang.com/guide
Next I watched these 5 mins video on YouTube Parts 1 - 6 - https://www.youtube.com/watch?v=ok3y4E5NEmw

Before installing SASS I have to learn on how to install it as an application. Starting with an open source application was a wiser choice. I used Scout-App (Free, Open Source) Windows Linux Mac. 
Link to scout app - https://scout-app.io/

Preprocessing - 
Once SASS is installed on my computer I learnt the core concepts of Preprocessing: A stylesheets are getting larger, more complex, and harder to maintain. This is where a preprocessor can help. Sass has features that don't exist in CSS yet like nesting, mixins, inheritance, and other nifty goodies that help you write robust, maintainable CSS.

Variables - 
Variables store information that you want to reuse throughout your stylesheet. You can store things like colors, font  or any CSS value you think you'll want to reuse. Sass uses the $ symbol to make something a variable. 

Nesting -
CSS has no nesting link a HTML structure. With SASS will let you nest your CSS selectors in a way that follows the same visual hierarchy of your HTML. 

Partials - 
You can create partial Sass files that contain little snippets of CSS that you can include in other Sass files. This is a great way to modularize your CSS and help keep things easier to maintain. A partial is a Sass file named with a leading underscore. You might name it something like _partial.scss. The underscore lets Sass know that the file is only a partial file and that it should not be generated into a CSS file. Sass partials are used with the @use rule.

The link below demonstrates SAAS code in PHP Storm. 

https://myjcuedu-my.sharepoint.com/:i:/g/personal/nishant_rana_my_jcu_edu_au/ERnAo6N5EElAvBG_UBV8I24BEdHOT8Bw4hoVkVWKfB5x5A?e=VtyHaV

The challenge I faced was running the code and figured out what the file extension for SAAS is .scss In the next few weeks, I will watch a few tutorials on how to use SAAS and hopefully will be able to use in our project.

This is code shows the SASS syntax

$font-stack:    Helvetica, sans-serif
$primary-color: #333

body
  font: 100% $font-stack
  color: $primary-color