# events-3import 'package:flutter/material.dart';

void main() => runApp(EventCateringApp());

class EventCateringApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Event & Catering App',
      home: EventHomePage(),
    );
  }
}

class EventHomePage extends StatelessWidget {
  final List<String> packageTypes = ['Package', 'Customized', 'Premium'];

  final List<Map<String, String>> categories = [
    {'title': 'Decoration', 'icon': '🎈'},
    {'title': 'Catering', 'icon': '🍽️'},
    {'title': 'Conventions', 'icon': '🏢'},
    {'title': 'Photography & Videography', 'icon': '📸'},
    {'title': 'Parlour & Accessories', 'icon': '💄'},
    {'title': 'Anchors & Actors', 'icon': '🎤'},
    {'title': 'DJ & Dance & Singers', 'icon': '🎶'},
    {'title': 'Guest House & Rooms', 'icon': '🏠'},
    {'title': 'Chocolates & Cakes', 'icon': '🍰'},
    {'title': 'Games & Entertainment', 'icon': '🎯'},
    {'title': 'Jewellery', 'icon': '💍'},
    {'title': 'Invitation Cards', 'icon': '💌'},
    {'title': 'Vehicles', 'icon': '🚗'},
    {'title': 'Return Gifts', 'icon': '🎁'},
    {'title': 'Decoration Items', 'icon': '🛒'},
    {'title': 'Makeup Artist', 'icon': '💄'},
    {'title': 'Mehandi Artist', 'icon': '🖌️'},
    {'title': 'Clothing & Garments', 'icon': '👗'},
    {'title': 'Purohith', 'icon': '🙏'}
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Event & Catering')),
      body: Column(
        children: [
          Padding(
            padding: EdgeInsets.all(8),
            child: Text(
              "Add/Display Event Services",
              style: TextStyle(fontWeight: FontWeight.bold, fontSize: 18),
            ),
          ),
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceEvenly,
            children: packageTypes
                .map((type) => Chip(label: Text(type)))
                .toList(),
          ),
          Expanded(
            child: GridView.count(
              crossAxisCount: 3,
              children: categories.map((cat) {
                return Card(
                  margin: EdgeInsets.all(8),
                  child: Center(
                    child: Column(
                      mainAxisAlignment: MainAxisAlignment.center,
                      children: [
                        Text(cat['icon'] ?? '', style: TextStyle(fontSize: 24)),
                        SizedBox(height: 8),
                        Text(cat['title']!,
                            textAlign: TextAlign.center,
                            style: TextStyle(fontSize: 14)),
                      ],
                    ),
                  ),
                );
              }).toList(),
            ),
          ),
        ],
      ),
    );
  }
}
