import 'package:flutter/material.dart';

void main(){
// Suggested code may be subject to a license. Learn more: ~LicenseLog:582589389.
// Suggested code may be subject to a license. Learn more: ~LicenseLog:2502514683.
  runApp(MyApp());
}

// Suggested code may be subject to a license. Learn more: ~LicenseLog:2526787138.
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: Scaffold(
        backgroundColor: const Color.fromARGB(255, 187, 223, 252),
        body: Center(
          child: Container(
            height: 300,
            width: 300,
            decoration: BoxDecoration(
// Suggested code may be subject to a license. Learn more: ~LicenseLog:2757113407.
              color: Colors.white,
              borderRadius: BorderRadius.circular(25),
            ),
            padding: EdgeInsets.all(25),
            child: Text(
              "ANJAY",
              style: TextStyle(
                fontSize: 40,
                color: Colors.blue,
                fontWeight: FontWeight.bold,
              ),
            ),
          ),
        ),
      ),
    );
  }
}
		
