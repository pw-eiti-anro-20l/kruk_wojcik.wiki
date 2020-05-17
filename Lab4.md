# Wstęp
Laboratorium polegało na stworzeniu dwóch węzłów. Pierwszy miał za zadanię interpolowania trajektorii w przestrzeni konfiguracyjnej. Drugi natomiast generowania, poprzez interpolację, pozycje pewnego układu w przestrzeni operacyjnej (Kartezjańskiej). Należało dwa typy interpolacji. W projekcie posłużono się językiem programowania Python.
# Uruchomienie projektu
W celu uruchomienia projektu należy wykonać poniższe komendy:
1. source devel/setup.bash (będąc jednocześnie w katalogu głównym projektu)*
2. W katalogu lab4/scripts wykonać: chmod +x jint.py oint.py start_oint.py
3. W katalogu głównym wykonać: roslaunch lab4 main.launch
4. Otworzyć nowy terminal (może być nowa zakładka) wykonać ponownie polecenie nr 1.
Następnie, w celu uruchomienia 1 zadania:
5. rosrun lab4 jint.py
6. Otworzyć nowy terminal a w nim wykonać polecenie nr. 1
7. rosservice call /jint_control_srv <dane>
W celu uruchomienia 2 zadania:
5. rosrun lab4 oint.py
6. Otworzyć nowy terminal a w nim wykonać polecenie nr. 1
7. rosservice call /jint_control_srv <dane>

*Komenda zależna jest od używanej powłoki np. dla zsh należy użyć source devel/setup.zsh

# Pliki źródłowe
* config/urdf_params.yaml - zawiera przeliczone paramatry DH na reprezentacje przystosowaną do URDF.
* launch/main.launch - launch, uruchamia rviz
* rviz/config.rviz - zawiera ustawienia startowe rviz
* src/interpolation.py - moduł odpowiadający za interpolację ruchu
* src/jint.py - pilk wykonywalny - odpowiada za uruchomienie węzła jint
* src/oint.py - plik wykonywalny - odpowiada za uruchomienie węzła oint
* src/set_robot_position.py - moduł odpowiadający za rozwiązanie prostego zagadnienia kinematyki
* src/start_oint.py - plik wykonywalny odpowiadający za ustawienie poseStamped w punkcie 0.0
* srv/jint.srv - określa request w service typu jint
* srv/oint.srv - określa request w service typu oint
* urdf/robot2.xacro - zawiera opis badanego robota w rviz
