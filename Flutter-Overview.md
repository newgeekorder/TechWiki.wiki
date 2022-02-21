## Flutter Overview 

Flutter Widgets 
- Scaffold 
- Container 
- Text
- Image 

## Getting Started 
```
flutter create <project name>
```

### Basic Application 
The entry point of the application is **main.dart** 
and the entry method is **main**

```dart 
main(){
 runApp(MyCoolClass());
}
```

A basic starter class is made up of widgets. They can be 
* statelessWidget - this class won't change over the life cycle of the widget 
* stateful??

When a widget is created (with an optional new method) the default **build** method is called 

A hello world widget class 

```dart
class MyCoolClass extends StatelessWidget{

Widget build(BuildContext context){
  // we leave out the optional new 
  return MaterialApp(
    home: Center(child:  Text('Hell world'),
   );
  }
}
}
```

### Layout 

### State Management 


## Flutter Local Storage 

## Flutter Modules 

