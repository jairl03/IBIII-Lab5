# IBIII-Lab5-Cadena de acondicionamiento de un ECG: amplificador de instrumentación y filtro activo pasa‑bajos
En la presente experiencia se recuperó, mediante simulación en LTspice, una señal de ECG de 1 mV contaminada por una interferencia de red de modo común de 60 Hz y 1 V de amplitud y por un ruido diferencial de 1 kHz y 0.2 mVpp, con el fin de comprobar el funcionamiento de una cadena de acondicionamiento formada por un amplificador de instrumentación de tres amplificadores operacionales (Gd = 1010) y el filtro pasa-bajos Sallen-Key del laboratorio anterior (R = 18 kΩ, fc = 62.39 Hz). La cadena se armó por etapas y en cada una se midió el nodo nuevo con análisis transitorio de 0 a 6 s, directivas .meas y la herramienta FFT, tomando solo el intervalo de 1 a 6 s. De esta manera, se comprobó que V(inp) es una senoidal de 60 Hz de 2.00 Vpp en la que el ECG no se distingue, mientras que la diferencia V(inp) - V(inm) mostró picos R de 1.10 mV. A la salida del amplificador de instrumentación la interferencia de 60 Hz desapareció y se obtuvo Vmax_ina = 1.11 V, y a la salida del filtro el pico de 1 kHz bajó de -23.11 dB a -75.71 dB, es decir, una atenuación de 52.60 dB, con Vmax_out = 0.996 V. Por último, el RR promedio de 0.7142 s dio una frecuencia cardiaca de 84.01 lpm, que coincide con los 84 lpm asignados al grupo.

# Integrantes
- Tito Fernandez, Dante Adrian           23190133
- Lázaro Canales, Jair Renato            23190377
- Arroyo Ramos, Rosbeth Nayelhy          23190114
- Sotomayor Villanueva Genny Solangch    23190393
