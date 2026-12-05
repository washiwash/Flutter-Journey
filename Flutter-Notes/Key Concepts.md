# Creating Project
1. Create a folder named it anything you want
2. right-click inside the folder and choose 'open in terminal'
3. run the command flutter create name-of-the-folder
# Widget inside Widget

Flutter is a widget inside a widget
**for example** 
*a child widget inside it there is a column widget and inside it there is children widget

# Widget vs. Argument

A **widget** is a capital letter
example:
**==🔵Text==**( 'Hello World'),

A **argument** is a small letter and to check argument press ctrl + tab example
Text('Hello', ==🟢**style**==: TextStyle(color: Colors.amber),),

*in order to put a widget in another widget we need an argument

# Types

## **Variable Types**

1. String name = 'Jane Doe';
2. int number = 1;
3. double temperature = 37.5;
4. List myList = {'John', 'Peter'};
5. Map<String,  dynamic> myMap = {'String': 'String', 'String', 'String2' :44444};

# Mouse Over

- debugShowCheckedModeBanner: false - removes banner
- after every comma you save it then will format it in a good way
- when hover it to widget it will give you information and answer


## Sample Code
```
import 'package:flutter/material.dart';

  

void main() {

  runApp(const MyApp());

}

  

class MyApp extends StatelessWidget {

  const MyApp({super.key});

  

  // This widget is the root of your application.

  @override

  Widget build(BuildContext context) {

    return MaterialApp(

      debugShowCheckedModeBanner: false,

      title: 'Flutter Demo',

      theme: ThemeData(

        colorScheme: .fromSeed(

          seedColor: Colors.deepPurple,

          brightness: Brightness.dark,

         ),

      ),

      home: const MyHomePage(title: 'Flutter Demo Home Page'),

    );

  }

}

  

class MyHomePage extends StatefulWidget {

  const MyHomePage({super.key, required this.title});

    final String title;

  

  @override

  State<MyHomePage> createState() => _MyHomePageState();

}

  

class _MyHomePageState extends State<MyHomePage> {

  int _counter = 0;

  

  void _incrementCounter() {

    setState(() {

 
      _counter++;

    });

  }

  

  @override

  Widget build(BuildContext context) {

   
    return Scaffold(

      appBar: AppBar(

     

        backgroundColor: Theme.of(context).colorScheme.inversePrimary,

     

        title: Text(widget.title),

      ),

      body: Center(

        

        child: Text('Hello', style: TextStyle(color: Colors.amber)),

      ),

      floatingActionButton: FloatingActionButton(

        onPressed: _incrementCounter,

        tooltip: 'Increment',

        child: const Icon(Icons.add),

      ),

    );

  }

}

```
```
```


