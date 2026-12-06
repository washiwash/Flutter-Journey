
# **Container** - where you put things
.```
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
. 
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

### Extensions Suggestions
- Image Preview
- Better Comment
- Awesome Flutter Snippets
- Material Icon Theme
