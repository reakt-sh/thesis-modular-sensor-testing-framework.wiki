1. Ich habe den Ordner ros2_ws/src gemountet und beginne im Order ws im container in src
2. dor fuerhre ich ros2 pkg create rail_demo --build-type ament_python --license MIT aus
oder ros2 pkg create rail_demo \
  --build-type ament_python \
  --license MIT \
  --maintainer-name "Max Mustermann" \
  --description "Train demo world & tools"

Was macht der Befehl?

Er erzeugt ein neues ROS-2-Package (ein Ordner mit Grundgerüst/Boilerplate) im aktuellen Verzeichnis.

Teile des Befehls
	•	ros2 pkg create
Das CLI-Kommando zum Anlegen eines neuen Pakets (legt package.xml, Build-Dateien usw. an).
	•	rail_demo
Paketname (frei wählbar → „Variable“).
Konventionen: nur Kleinbuchstaben, Ziffern und Unterstrich, mit Buchstaben beginnen (z. B. rail_demo, my_robot_1). Keine Bindestriche.
	•	--build-type ament_python
Buildsystem/Projekttyp. Häufige Werte:
	•	ament_python → reines Python-Paket (erstellt setup.py/setup.cfg).
	•	ament_cmake → C++ (oder gemischt) mit CMakeLists.txt.
Merke: Python → rclpy-Nodes; C++ → rclcpp-Nodes.
	•	--license MIT
Trägt die Lizenzkennung in package.xml ein. Beispiele: MIT, Apache-2.0, BSD-3-Clause. (Kannst du später ändern.)

Nützliche weitere Flags (Kurz-Spickzettel)
	•	--node-name NAME
Legt eine Beispiel-Node an (für ament_python z. B. ein ausführbares Skript; für ament_cmake eine Beispiel-Quelle + Executable-Eintrag).
	•	--dependencies <dep1> <dep2> ...
Schreibt Laufzeitabhängigkeiten in package.xml (und richtet beim Python-Typ die entry_points etc. passend ein).
Beispiele: rclpy, geometry_msgs, sensor_msgs, nav_msgs, rclcpp (für C++).
	•	--maintainer-name "Dein Name"
Setzt den Maintainer-Namen in package.xml.
	•	--maintainer-email "du@example.com"
Setzt die Maintainer-E-Mail in package.xml.
	•	--description "Kurzbeschreibung"
Beschreibungstext fürs Paket.
	•	--destination-directory /ws/src
Zielordner, in dem das Paket erstellt wird (sonst: aktuelles Verzeichnis).
	•	--package-format 3
Formatversion der package.xml (Standard ist heute i. d. R. 3).

(Es gibt je nach ROS-Version noch ein paar Spezialoptionen, aber das oben deckt 99 % der Fälle ab.)