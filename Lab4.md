# Wstęp
Laboratorium polegało na stworzeniu dwóch węzłów. Pierwszy miał za zadanię interpolowania trajektorii w przestrzeni konfiguracyjnej. Drugi natomiast generowania, poprzez interpolację, pozycje pewnego układu w przestrzeni operacyjnej (Kartezjańskiej). Należało dwa typy interpolacji. W projekcie posłużono się językiem programowania Python.
# Uruchomienie projektu

# Pliki źródłowe
* config/urdf_params.yaml - zawiera przeliczone paramatry DH na reprezentacje przystosowaną do URDF.
* launch/main.launch - launch, uruchamia rviz
* rviz/config.rviz - zawiera ustawienia startowe rviz
* src/interpolation.py - moduł odpowiadający za interpolację ruchu
* src/jint.py - pilk wykonywalny - odpowiada za uruchomienie węzła jint
* src/oint.py - plik wykonywalny - odpowiada za uruchomienie węzła oint
* src/set_robot_position.py - moduł odpowiadający za rozwiązanie prostego zagadnienia kinematyki
