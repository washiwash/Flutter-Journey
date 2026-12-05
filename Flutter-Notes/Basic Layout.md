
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