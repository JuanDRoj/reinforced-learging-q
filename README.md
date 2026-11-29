# Navegación con Q-learning en un cuarto con obstáculos móviles

## Instalación

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux / macOS
source venv/bin/activate

pip install -r requirements.txt
```

## Ejecución

1. Abrir `Proyecto_final_RL.ipynb` en Jupyter o VS Code.
2. Seleccionar el entorno `venv`.
3. Ejecutar todas las celdas.

El notebook busca las Q-tablas `qtable_blind.csv` y `qtable_radar.csv`, primero en `results/qtables/` y luego en la carpeta raíz.

- **Si las encuentra,** las carga y no vuelve a entrenar.
- **Si no las encuentra,** entrena los dos agentes (unos 1.5 minutos) y guarda las Q-tablas en `results/qtables/`.
- **Para forzar un entrenamiento nuevo,** cambiar `FORCE_TRAINING = True` en la configuración.

Los resultados (figuras, tablas y el video `demo.mp4`) se guardan en la carpeta `results/`.
