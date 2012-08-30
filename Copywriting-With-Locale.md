Locale is a powerful copywriting tool. In this tutorial, we're going to build a simple [Ruby on Rails](http://rubyonrails.org) project, and connect it to [localeapp.com](http://localeapp.com) by following the steps below. If you've already mastered the basic setup, fast-forward to our next tutorial [Translating With Locale](Translating-With-Locale).

- Create a Locale Account
- Create a Locale Project
- Create a Ruby on Rails Application
- Install the Locale Gem
- Create a View
- Create Two *Copy Keys*
- Add the Copy

# Create a Locale Account

First, you'll need a Locale account. Visit [localeapp.com](http://localeapp.com) in your browser, and choose *sign up* from the menu.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/1.jpg)

You can enter your details here, or sign in using [GitHub](http://github.com) if you prefer.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/2.jpg)
![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/3.jpg)

Once logged in, you should see your empty *projects* page. We're going to add a new *private project*.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/4.jpg)

# Create a Locale Project

Choose the topmost *plus* button to create your private project.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/5.jpg)

Now give the project a name such as "Locale Test Site", and confirm it by choosing *create project*.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/6.jpg)

Your Locale project is now active, and you should see some *installation instructions* pop up. Leave the instructions open, as we'll need them later.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/7.jpg)

# Create a Ruby on Rails Application

Now we'll create a Ruby on Rails application using the normal procedure. You'll need to open a terminal, and make sure [Rails is installed on your system](http://guides.rubyonrails.org/getting_started.html#installing-rails).

Type the following two commands at the prompt:

    cd ~/Sites
    rails new LocaleTestSite

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/8.jpg)

You should see Rails creating lots of files, and listing gems that have been updated.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/12.jpg)

Finally, enter the application folder, as we'll need to be there to give it commands:

    cd ./LocaleTestSite

# Install the Locale Gem

We now have a working Locale project, and a Ruby on Rails application. To connect them together, Locale provides a handy Ruby Gem that does all the work. To get it installed, we're going to follow the instructions given earlier when we created the Locale project.

Specify the gem by adding `gem 'localeapp'` at the end of the `Gemfile` in your Rails application.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/12a.jpg)

To install it, go back to the terminal and issue the following command:

    bundle update
    
Now initialize your Locale project using the command:

    bundle exec localeapp install <YOUR_API_KEY>

The API Key is the long string of characters shown in the project instructions. In fact, the instructions contain the whole command, so you can simply copy and paste it.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/13.jpg)

If the gem is working, you should see a 'Success!' message.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/14.jpg)

# Create a View

All the basic set-up is now done. But we need a page on our site to add copy to! Create a view with the following command:

    rails generate controller homepage index

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/15.jpg)

When the files have been create, open a new terminal tab and start the Rails server with:

    rails server

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/16.jpg)

When the server has had a few seconds to start, visit [localhost:3000/homepage/index](http://localhost:3000/homepage/index) in your browser, and you should see the new page with its placeholder text.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/17.jpg)

# Create Two *Copy Keys*

In Ruby on Rails, snippets of copy are identified by *keys*. We're going to add some so that Locale can pick them up and enable us to edit the text they represent.

In the Rails applications, open `app/views/homepage/index.html.erb`. It's the source file for the view we just created.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/18.jpg)

Change the contents to:

    <h1><%= translate 'homepage.title' %></h1>
    <p><%= translate 'homepage.message' %></p>

`homepage.title` and `homepage.message` are the copy *keys*, and `translate` is the command which tells Rails to find their text in the current language.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/20.jpg)

Now reload the page in your browser. The keys themselves are shown, as well as the current language ("en"). Time to add the actual text!

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/21.jpg)

# Add the Copy

Go back to your projects page on [localeapp.com/projects](http://localeapp.com/projects). You should see the *Locale Test Site* project listed - press the title to view it.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/22.jpg)

Voila! Locale shows that one language is being used ("en"), and that there are two new keys without any content (the red "2").

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/23.jpg)

Choose *English*, and you'll see several folders in addition to the *homepage* folder that corresponds to the keys we created. Where have these come from? They're actually bits of copy from Rails itself such as default error messages and date and time formats. Locale shows them automatically so you can edit all the default application text.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/24.jpg)

However, right now we're only interested in the *homepage* folder. Choose it from the menu and you should see the *title* and *message* keys we added to our Rails app in the *homepage* view.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/24a.jpg)

Enter your copy in the boxes and choose *update* to save it.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/25.jpg)

Simply reload the page in your browser again, and you should see the updated copy.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/copywriting-with-locale/27.jpg)

That's all there is to it! You've built your first Rails application with Locale, and added some text. It's a simple example, but the real power of Locale is that many copywriters can be [added to work on the project](Add-Translators-to-a-Project), and all be writing copy [in different languages](Add-Locales-to-a-Project).

---

To learn how to keep a multilingual application up-to-date with Locale, [follow our next tutorial on translation](Translating-With-Locale).