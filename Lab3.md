# Cel projektu
Zadanie polegało na rozwinięciu projektu nr. 2. Należało dodać dwa węzły, które rozwiązuja proste zagadnienie kinematyki manipulatora. Jeden węzeł rozwiązuje zagadnienie przy użyciu KDL a drugi bez używania KDL. Należało również uwzględnić ograniczenia ruchów co do zakresu ruchu stawów.

# Uruchomienie projektu
# Pliki źródłowe
* config/urdf_params.yaml - plik zawierający przeliczone paramatry DH na reprezentacje przystosowaną do URDF.
* launch/main.launch - launch, uruchamiający rviz
* launch/kinematic.launch - launch służący do uruchomienia w rviz węzłów odpowiadających za rozwiązywanie prostej kinematyki
* rviz/config.rviz - zawiera ustawienia startowe rviz
* urdf/robot2.xacro - opisuje strukturę oraz wygląd badanego robota w rviz.
* scripts/kdl_dkin.py - skrypt rozwiązujący proste zagadnienie kinematyki robota przy użyciu KDL
* scirpts/nonkdl_dkin.py - skrypt rozwiązujący proste zagadanie kinematyki robota bez użycia KDL
