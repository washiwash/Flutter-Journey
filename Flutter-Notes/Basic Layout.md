
# **Container** - where you put things

```
  body: Center(
        child: Container(

          width: 200,

          height: 200,

          decoration: BoxDecoration(

            borderRadius: BorderRadius.circular(25.0),

            color: Colors.red,

          ),

          child: Text('Hello', style: TextStyle(color: Colors.amber)),

        ),

      ),
```

double.infinity - takes all the remaining spaces
```
height: double.infinity,
```

```
body: Center(

        // Center is a layout widget. It takes a single child and positions it

        // in the middle of the parent.

        child: Container(

          width: double.infinity,

          height: double.infinity,

          margin: EdgeInsets.all(50.0),

          padding: EdgeInsets.all(50.0),

          decoration: BoxDecoration(

            borderRadius: BorderRadius.circular(25.0),

            color: Colors.red,

          ),

          child: Container(

            width: 200,

            height: 200,

            decoration: BoxDecoration(

              borderRadius: BorderRadius.circular(25.0),

              color: Colors.orange,

            ),

            child: Text('Hello', style: TextStyle(color: Colors.amber)),

          ),

        ),

      ),
```


# Column - align widgets vertically

```
child: Column(

          mainAxisAlignment: MainAxisAlignment.center,

          mainAxisSize: MainAxisSize.min,

          // crossAxisAlignment: CrossAxisAlignment.end,

          children: [

            Container(

              width: 100.0,

              height: 100.0,

              decoration: BoxDecoration(

                borderRadius: BorderRadius.circular(25.0),

                color: Colors.red,

              ),

            ),

            Container(

              width: 100.0,

              height: 100.0,

              padding: EdgeInsets.all(50.0),

              decoration: BoxDecoration(

                borderRadius: BorderRadius.circular(25.0),

                color: Colors.red,

              ),

            ),

          ],

        ),
```

## Row - align widgets horizontally

```
 child: Container(

          width: double.infinity,

          height: 300,

          color: Colors.amber,

          child: Row(

            mainAxisAlignment: MainAxisAlignment.spaceBetween,

            crossAxisAlignment: CrossAxisAlignment.end,

            children: [

              Container(

                width: 100.0,

                height: 100.0,

                decoration: BoxDecoration(

                  borderRadius: BorderRadius.circular(25.0),

                  color: Colors.red,

                ),

              ),

              Container(

                width: 100.0,

                height: 100.0,

                padding: EdgeInsets.all(50.0),

                decoration: BoxDecoration(

                  borderRadius: BorderRadius.circular(25.0),

                  color: Colors.red,

                ),

              ),

            ],

          ),

        ),
```

## Center - it takes a single child then position that in middle of the parent

```
 Container(

                width: 100.0,

                height: 100.0,

                decoration: BoxDecoration(

                  borderRadius: BorderRadius.circular(25.0),

                  color: Colors.red,

                ),

                child: Center(child: Text("I'm Center")),

              ),
```

## Images - you can add picture in a widget


*when you wan to insert an image from a website*

```
Image.network(

        'https://images.unsplash.com/photo-1796079041412-b4e955b591b4?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',

        height: double.infinity,

        fit: BoxFit.cover,

      ),
```

*inside your folder and make sure to add the added image in `pubsec.yaml`*
*after adding it either press the download icon or run `flutter pub get`*
*if not working close VS CODE and launch it again*
```
assets:

   - assets/images/
```


```
body: Image.asset(

        'assets/images/hotel-bg.jpg',

        height: double.infinity,

        fit: BoxFit.cover,

      ),
```

### Visual Code Extensions Suggestions
- Image Preview
- Better Comment
- Awesome Flutter Snippets
- Material Icon Theme

## Stack -  is a layout widget that layers its children on top of each other

```
body: Stack(

        children: [

          Image.asset(

            'assets/images/flutter.jpg',

            fit: BoxFit.cover,

            height: 300,

          ),

          SizedBox(height: 100, child: Center(child: Text('Sample Text'))),

        ],

      ),
```


## Padding - adding a space inside a widget

```
Padding(padding: EdgeInsetsGeometry.all(100)),
```

*use only Padding if that is your only purpose, it is less expensive for your application*
```
body:Padding(
),


```


## Sizedbox - a empty box that only have a height and a width 

```
 SizedBox(height: 100, child: Center(child: Text('Sample Text'))),
```

## Icon - creates an Icon

```
        leading: Icon(Icons.notification_add, color: Colors.blueAccent),
```
## ListTile - a widget to display a row in a list

```
 ListTile(

            leading: Icon(Icons.import_contacts),

            tileColor: Colors.blue,

            title: Text('Flutter'),

            trailing: Text('Sample'),

          ),
```

## Print - for debugging purposes
```
  onTap: () {

              print('you clicked on something');

            },
```


## Wrap - a widget that arrange overflowing items into a new line

```
body: Wrap(

        children: [

          Text(

            'lorem ipsum dolor sit amet consectetur adipiscing elit amet quod dolores',

          ),

          Text(

            'lorem ipsum dolor sit amet consectetur adipiscing elit amet quod dolores',

          ),

          Text(

            'lorem ipsum dolor sit amet consectetur adipiscing elit amet quod dolores',

          ),

        ],

      ),
```