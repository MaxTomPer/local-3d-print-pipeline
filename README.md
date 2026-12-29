# Local 3D Print Pipeline

Ecosistema nativo, 100 % local y de código abierto diseñado para cerrar la brecha entre la **generación 3D local con IA** y la **imprimibilidad real en FDM**, sin suscripciones en la nube ni sistemas de créditos.

## Problema que resuelve
1. **Mallas generadas por IA no imprimibles:** Los modelos 3D generados localmente suelen tener bordes rotos (*non-manifold*), normales invertidas o escalas incorrectas que fallan al abrirse en laminadores como Orca Slicer.
2. **Barrera de hardware (solo CUDA):** Gran parte de los flujos locales de IA 3D y producción audiovisual fallan en GPUs que no son NVIDIA. Este proyecto documenta e integra flujos reproducibles compatibles con hardware AMD (ROCm).

## Uso rápido
```bash
pip install -r requirements.txt
python scripts/validate_mesh.py modelo.obj --repair --target-height 100 --output listo_para_imprimir.stl
