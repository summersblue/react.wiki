https://github.com/setthvincent/javascripting
http://nodeschool.io/zh-cn

npm install -g javascripting
javascripting 
#1 INTRODUCTION 
mkdir javascripting
cd javascripting  
touch introduction.js  
vi introduction.js  content:   console.log('hello');    :wq
javascripting verify introduction.js  

#2 VARIABLES 
> variables.js
vi variables.js
var example = 'some string';
console.log(example);
javascripting run variables.js
javascripting verify variables.js

#3 STRINGS
vi strings.js
var someString = 'this is a string'; 
console.log(someSting);
javascripting verify strings.js

#4 STRING LENGTH 
vi string-length.js
var example ='example string';
console.log(example.length);
javascripting verify string-length.js

#5 REVISING STRINGS 
vi revising-strings.js
var pizza = 'pizza is  alright';
pizza = pizza.replace ('alright','wonderful');
console.log(pizza);
  javascripting verify revising-strings.js
#6 NUMBERS
vi numbers.js
example = 123456789;
console.log(example);
javascripting verify numbers.js
#7 ROUNDING NUMBERS
vi rounding-numbers.js
roundUp = 1.5;
var rounded = Math.round(roundUp);
console.log(rounded);
javascripting verify rounding-numbers.js

#8 NUMBER TO STRING 
vi number-to-string.js
var n = 128;
n = n.toString();
console.log(n);
javascripting verify number-to-string.js
#9 IF STATEMENT
vi if-statement.js
var fruit ='orange';
if(fruit.length > 5) {
console.log('The fruit name has more than five characters.');
}
else {
console.log('The fruit name has five characters or less.);
}

#10 FOR LOOP
vi  for-loop.js
var total = 0;
var limit = 10;
for (i=0;i<limit;i++) {
total += i;
console.log(total);
}
#11 ARRAYS
vi  arrays.js
var pizzaToppings = ['tomato sauce','cheese','pepperoni'];
console.log(pizzaToppings);

#12 ARRAY FILTERING
vi array-filtering.js
var numbers =  [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
var filtered = numbers.filter(function evenNumbers(number){
return number %2 ===0;
} );
console.log(filtered);
javascripting verify array-filtering.js 
#13  ACCESSING ARRAY VALUES  
vi accessing-array-values.js
var food = ['apple','pizza','pear'];
console.log(food[1],food[2]);


#14 LOOPING THROUGH ARRAYS

vi looping-through-arrays.js
var pets = ['cat','dog','rat'];
for(i=0;i<3;i++){
pets[i] = pets[i]+'s';}
console.log(pets);

#15 OBJECTS
vi objects.js
var pizza = {
toppings: ['cheese','sauce','pepperoni'],
crust:'deep dish',
serves:2
};
console.log(pizza);

#16 OBJECT PROPERTIES
vi object-properties.js
var food = {
types:'only pizza'
};

console.log(food.types);
#17 FUNCTIONS
vi functions.js
function eat(food){
return food + 'tested really good.';
}
console.log(eat(bananas));
#18 FUNCTION ARGUMENTS                                                                                                                                      
vi function-arguments.js
function math (a ,b,c){
return b*c+a;
}
console.log(math(53,61,67));
#SCOPE
vi scope.js
var a = 1,b = 2,c = 3;
（function firstFunction(){
var b = 5,c = 6;
(function seconfFunction(){
bar b = 8;
(function thirdFunction(){
var a =7,c =9;
(function fourthFunction(){
var a = 1,c =8;
})();
})();
})();

})();
