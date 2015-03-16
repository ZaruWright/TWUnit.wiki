# TWUnit 
Version TWUnit 1.0.0

TWUnit is a tool that allow you test your Javascript code with assets.
You can test a boolean option and shows in your html code differents
messages depends on the results of the asserts.

TWUnit also allows you to create modules to group your test and with this
form do the work more easy and nice to see.

## Usage
To can use this tool you have to include a element `<div id='twunit'> </div>` in your html body. Also requires
jquery.

The first that there is to know is about the two kinds of list in TWUnit. The first is called "void module", I named it just like that because only have assets and no have name. The another case is the module list, it is characterized by have a list of assert for each module that you have. If you don't understand the explanation, doesn't matter, I'm going to do an example now.

Now we are going to create a little example to see how works TWUnit.

This is the html that we use to the explanation:

```html
<!DOCTYPE html>

<html>

	<head>

		<meta charset="utf-8" />
		<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
		<link rel="stylesheet" href="./TWUnit.css">
		<title> TWUnit </title>
        <script src="TWUnit.js"></script>
	</head>
	<body>
		<script src="example.js"></script>
		<div id="twunit"> 
		</div>
		
	</body>

</html>
```

### Void Module (example.js)
```javascript
window.onload = main;

function main (){
	var pointA = {
	  x: 3,
	  y: 5
	}

	var pointB = {
	  x: 1,
	  y: 1
	}

	var pointC = pointA;

	var tw = new TWUnit();
	tw.addAssert("Points 1", pointA === pointB, "Are Equals!!", "Aren't equals, what a pity :(");
	tw.addAssert("Points 2", pointA === pointC, "Are Equals!!", "Aren't equals, what a pity :(");
	tw.addAssert("Points 3", pointB === pointC, "Are Equals!!", "Aren't equals, what a pity :(");

	tw.runAsserts();

	if (tw.assertsOk())
		console.log("You are good!!!");
	else
		console.log("Are you kidding?");
}
```

The output is:

	Points 1: Aren't equals, what a pity :(
	Points 2: Are Equals!!
	Points 3: Aren't equals, what a pity :(


### Module List (example.js)

```javascript
window.onload = main;

function main (){
	var pointA = {
	  x: 3,
	  y: 5
	}

	var pointB = {
	  x: 1,
	  y: 1
	}

	var pointC = pointA;

	var tw = new TWUnit();
	tw.addAssert("Points 1", pointA === pointB, "Are Equals!!", "Aren't equals, what a pity :(");
	tw.addAssert("Points 2", pointA === pointC, "Are Equals!!", "Aren't equals, what a pity :(");
	tw.addAssert("Points 3", pointB === pointC, "Are Equals!!", "Aren't equals, what a pity :(");
	tw.addModule("Points Module");

	tw.addAssert("Sum 1", sum(2,3) == 3, "Very Good!", "Do you know how to sum numbers?");
	tw.addAssert("Sum 2", sum(2,3) == 4, "Very Good!", "Do you know how to sum numbers?");
	tw.addAssert("Sum 3", sum(2,3) == 5, "Very Good!", "Do you know how to sum numbers?");
	tw.addModule("Sum Module");

	tw.runModules();

	if (tw.moduleOk("Points Module"))
		console.log("Points Module are true!");
	else
		console.log("Points Module are false... :(")

	if (tw.modulesOk())
		console.log("All modules are true");
	else
		console.log("You fail...");

}

function sum (number1, number2){
	return number1 + number2;
}
```
The output is :

	Points Module
		Points 1: Aren't equals, what a pity :(
		Points 2: Are Equals!!
		Points 3: Aren't equals, what a pity :(
	Sum Module
		Sum 1: Do you know how to sum numbers?
		Sum 2: Do you know how to sum numbers?
		Sum 3: Very Good!

I'll write more when I have time, I hope that will be helpful for someone.

See you soon!!