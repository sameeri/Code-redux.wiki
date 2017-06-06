### The days before React

Pete Hunt spoke about react in a conference. 

What was the entire world adopting/using at the time? Angular 1.x

#### Angular 1.x

Angular brought in concepts of the MVC pattern used by backend codebases such as C#'s ASP.NET MV, Java Spring and introduced a way of organizing code into a set of constructs. 
* Controllers
* Services
* Constants

etc.

And it introduced 'Dependency Injection', a very common idea to inject services.

Everyone was excited. There were a lot of jobs. A lot of demand. A lot of cool techniques on the front end and books, courses, and conferences, excitement, happiness, frustration etc.

#### React

React came about and introduced new ideas, new paradigms. 

React said - Okay! There are many parts to a user interface. We think in terms of components. You can think of react as the `View` of the MVC.

Although the concept of a component was nothing new, react's docs showed how to think in terms of components.

It gave a technique - Virtual DOM and showed how minimal updates to the DOM could improve the performance of the web.

React said - Components are just JavaScript objects. But you don't need to write JavaScript. Here's a DSL of sorts. JSX.

And now you can think of your code in familiar HTML.

I will convert the JSX for you into the JavaScript.

React became a thing.

Everyone started looking at React.

It became the cool kid in the town. 

Obviously for two reasons:

* The ideas it brought along to the table
* It being a Facebook library.


### The dawn of Facebook open source adoption

Facebook's react created waves.

Everyone studied react. 

The cycle followed. Books, courses and stuff like that.

A big question however for any engineer using new things, languages, technologies, tools is - how do i design and architect systems and applications?

This is a challenge.

The biggest question is - How do i articulate various responsibilities viz. data fetches, application data, various other responsibilities, if i start using react.

### Flux

Facebook Engineers are no different from other engineers. They are human beings.

They would definitely have the same questions - how do we architect our applications.

One day, at a conference, Jing Chen introduced - Flux. 

Flux is a strategy to build application architecture using react.

Since teams inside Facebook are using react. Now they need to come with a mental model. 

Absolutely necessary inside any team.