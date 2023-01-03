**Only Vocabustudy Blog Editors will find use from this page. You don't need this if you aren't a blog editor.**

# How to Add a Post to the Blog

## Creating your Post

We use [Bulma](https://bulma.io) as the UI Kit for the Vocabustudy Blog. That means an article's HTML code will look like this:

```
<div class="card article">
                <div class="card-content">
                    <div class="media">
                        <div class="media-content has-text-centered">
                            <p class="title article-title">Cool Article Name</p> // *** 1.
                            <div class="tags has-addons level-item">
                                <span class="tag is-rounded is-primary"><a href="https://github.com/IMGROOT2" style="color:white">Ruhan Gupta</a></span> // *** 2.
                                <span class="tag is-rounded">Jan 3, 2023</span> // *** 3.
                            </div>
                        </div>
                    </div>
                    <div class="content article-body">
                        <p>Cool Article Info</p> // *** 4.
                    </div>
                </div>
            </div>
```
This is a lot! What do you really need to edit? 4 Lines of code, really. Look at the above snippet for the 4 lines you need to change.

1. This is the name of the article. Replace `Cool Article Name` with the name of your article.
2. This is the author's information. Replace `https://github.com/IMGROOT2` with your favorite social link, and `Ruhan Gupta` with your full name.
3. This is the date. Replace `Jan 3, 2023` with the date. Write the first three letters of the month, followed by the number of the month, followed by the four-digit year. Be sure to add commas and spaces!
4. This is the article's body. This `<div>` is where you can go wild. Add images, text decoration, subtitles, and more! Be sure to keep it professional.

## Adding Your Post to the Website

Alright, now you're done making your article code. Now, what? Time to add it to [the index.html file.](https://github.com/For-0/vocabustudy-blog/blob/main/index.html)

1. Find the below section the code:

```
            <!--    BEGINNING This is the latest post. Move this down to Previous Posts if it is not the most current.        -->
(some code)
            <!--    END This is the latest post. Move this down to Previous Posts if it is not the most current.        -->
```

Copy the code in between the `BEGINNING` and `END` comments, and then replace it with your article code. You have just added your post to the latest posts section!

Now, find the below line of code: 

`            <!--    BEGINNING These are the Previous Posts. If there is a new Latest Post, move the current Latest Post directly under here.        -->`

Copy and paste the `(some code)` article code you copied previously **directly underneath this comment.** Essentially, you are adding the previous "latest post" to the top of the "previous posts" category.

You have added the second-latest post to the top of the previous posts' category. Great job!

That's all! Save the code, commit, and push the code to GitHub. You're done now! You likely will not need this tutorial Wiki page again, but it's a helpful reminder if you need one.

Happy editing and writing!