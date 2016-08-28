_documentation in progress!_

<h3>I'm an administrator. What can I do?</h3>
<ol>
    <li>The People, Photos and Notes links above allow you to create new content.</li>
    <li>Clicking your name in the top right will allow you to access the administrative tools.</li>
</ol>

<h3>How do I make another user an administrator?</h3>
You will need the user's email that they registered with. Then, at a terminal, run the following command:
<pre>rake permissions:give[USER_EMAIL_HERE]</pre>
Or, with docker,
<pre>docker-compose run web rake permissions:give[USER_EMAIL_HERE]</pre>
<br/>
<p>That's it! That's all the website can currently do.</p>

<h2>more help</h2>
<h3>What is familiar?</h3>
<p><strong>Familiar</strong> is a genealogy website builder created by <a href="http://rysavys.me/">yours truly, Mitchell Rysavy</a>.</p>

<h3>It doesn't work.</h3>
<p>What doesn't work? There are almost certainly bugs, but I have to know the problem you're having in order to fix it.</p>

<h3>How can I contact you?</h3>
<p>Send me an email to <a href="mailto:mitchell.rysavy@gmail.com">mitchell.rysavy@gmail.com</a>.</p>