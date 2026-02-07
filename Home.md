Welcome to the sky_app wiki!
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() {
  runApp(SkyApp());
}

class SkyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'SKY Dashboard',
      theme: ThemeData(
        primarySwatch: Colors.blueGrey,
        brightness: Brightness.dark,
      ),
      home: DashboardScreen(),
    );
  }
}

class DashboardScreen extends StatefulWidget {
  @override
  _DashboardScreenState createState() => _DashboardScreenState();
}

class _DashboardScreenState extends State<DashboardScreen> {
  String responseText = "";
  String apiUrl = "http://192.168.1.10:5000/command"; // API ديال SKY Brain

  // ارسال الامر
  Future<void> sendCommand(String command) async {
    try {
      var res = await http.post(Uri.parse(apiUrl),
          headers: {"Content-Type": "application/json"},
          body: json.encode({"command": command}));
      var data = json.decode(res.body);
      setState(() {
        responseText = data["response"];
      });
    } catch (e) {
      setState(() {
        responseText = "خطأ فالاتصال";
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text("SKY Dashboard"),
        centerTitle: true,
      ),
      body: Container(
        padding: EdgeInsets.all(16),
        child: Column(
          children: [
            // حالة النظام
            Card(
              color: Colors.blueGrey[800],
              child: ListTile(
                title: Text("حالة النظام"),
                subtitle: Text(responseText.isEmpty
                    ? "جاهز لاستقبال الأوامر"
                    : responseText),
              ),
            ),
            SizedBox(height: 16),
            // تحكم بالأجهزة
            Text("تحكم في المنزل", style: TextStyle(fontSize: 18)),
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              children: [
                ElevatedButton(
                    onPressed: () => sendCommand("شعل الضو"),
                    child: Text("شعل الضوء")),
                ElevatedButton(
                    onPressed: () => sendCommand("طفي الضو"),
                    child: Text("طفي الضوء")),
              ],
            ),
            SizedBox(height: 16),
            // سيناريوهات
            Text("السيناريوهات", style: TextStyle(fontSize: 18)),
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              children: [
                ElevatedButton(
                    onPressed: () => sendCommand("سينما"),
                    child: Text("سينما")),
                ElevatedButton(
                    onPressed: () => sendCommand("ليل"),
                    child: Text("ليل")),
                ElevatedButton(
                    onPressed: () => sendCommand("خروج"),
                    child: Text("خروج")),
              ],
            ),
            SizedBox(height: 16),
            // تحكم الأجنحة والحركة
            Text("الطيران والحركة", style: TextStyle(fontSize: 18)),
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              children: [
                ElevatedButton(
                    onPressed: () => sendCommand("طلع جناح"),
                    child: Text("إقلاع")),
                ElevatedButton(
                    onPressed: () => sendCommand("هبط"),
                    child: Text("هبوط")),
                ElevatedButton(
                    onPressed: () => sendCommand("مشِ"),
                    child: Text("المشي")),
                ElevatedButton(
                    onPressed: () => sendCommand("وقف"),
                    child: Text("توقف")),
              ],
            ),
            SizedBox(height: 16),
            // معلومات اضافية
            Card(
              color: Colors.blueGrey[700],
              child: ListTile(
                title: Text("ملاحظات"),
                subtitle: Text(
                    "يمكنك التحكم في جميع الأجهزة، تشغيل السيناريوهات، والتحكم في الأجنحة والحركة من هنا."),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
