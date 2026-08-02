# Habilidad EB-2 NIW DIY

Una habilidad reutilizable de Codex para preparar un paquete de solicitud I-140 de exención de interés nacional EB-2 (NIW) presentado por el propio solicitante, con especial atención a la presentación en línea.

Esta habilidad está diseñada para solicitantes y colaboradores que buscan un flujo de trabajo repetible para:

- asignar pruebas a los tres criterios del caso Dhanasar
- redactar y perfeccionar una carta de solicitud de NIW
- redactar cartas de recomendación técnicamente cercanas e independientes
- organizar las pruebas en las categorías de carga en línea del USCIS
- crear paquetes PDF con nombres claros y consistentes
- convertir PDFs con muchas capturas de pantalla en archivos legibles de tamaño carta estadounidense para su carga
- gestionar PDFs incompatibles con la carga aplanándolos o dividiéndolos en paquetes seguros para la carga

## Qué incluye

- `SKILL.md`
  El flujo de trabajo principal y las reglas de decisión para la preparación del paquete NIW.
- `references/petition_letter.md`
  Guía para estructurar una carta de solicitud de NIW sólida.
- `references/online_filing_mapping.md`
  Guía para la命名nomenclatura de paquetes y las categorías de carga en línea del USCIS.
- `references/recommendation_letters.md`
  Guía para distinguir entre cartas de recomendación dependientes e independientes.
- `scripts/merge_pdfs.sh`
  Fusionar PDFs relacionados en un único paquete PDF.
- `scripts/normalize_to_letter.sh`
  Convertir PDFs con muchas capturas de pantalla o de tamaño mixto en páginas de tamaño carta estadounidense estándar.
- `agents/openai.yaml`
  Metadatos de interfaz de usuario para utilizar esta habilidad en entornos de habilidades Codex/OpenAI.

## Uso previsto

Esta habilidad está diseñada para la organización de documentos, el apoyo a la redacción y la creación de paquetes. No constituye asesoramiento legal. Los requisitos de presentación, las tarifas, las ediciones de formularios y las direcciones del USCIS cambian con el tiempo y deben verificarse en fuentes oficiales antes de la presentación.

## Patrón de uso sugerido

1. Confirmar el método de presentación:
   `grado avanzado` vs. `habilidad excepcional`, y `en línea` vs. `en papel`.
2. Construir el mapa de pruebas basado en el caso Dhanasar.
3. Redactar una carta de solicitud densa en hechos y basada en políticas y estándares gubernamentales.
4. Redactar cartas de recomendación distintas con lenguaje citable y adecuado al rol.
5. Crear paquetes PDF listos para la carga que se ajusten a las categorías de carga del USCIS.
6. Normalizar los archivos PDF de apoyo de tamaño mixto antes de la carga final.
7. Aplanar o reconstruir paquetes con muchas capturas de pantalla si el cargador del USCIS los rechaza.

## Modelo actual listo para la carga

La estructura actual recomendada para la carga en línea en este repositorio utiliza:

- `NIW-01` a `NIW-07` para el conjunto principal de pruebas de NIW
- registros académicos empaquetados, como `AcademicRecord_USC_MS_Packet.pdf`
- PDFs de aclaración para categorías heredadas o no aplicables cuando sea útil
- `ETA-9089_Final_Determination.pdf` bajo `Evidencia Adicional`
- un paquete de revisión por pares híbrido y seguro para la carga: `NIW-05_Peer_Review_And_Awards_Packet_Hybrid.pdf`

Consulta `references/online_filing_mapping.md` para ver el árbol de carga específico.

## Instalación / reutilización

Si utilizas habilidades de Codex directamente, coloca esta carpeta en tu directorio de habilidades y ejecútala con:

`$niw-eb2-niw-online-diy`

Si publicas esto como un repositorio independiente, esta carpeta ya está estructurada para que la raíz del repositorio pueda ser esta carpeta en sí misma.

## Licencia

Este paquete público se publica bajo la licencia MIT. Para un repositorio de habilidades ligero que contenga documentación y pequeños scripts de utilidad, MIT suele ser la licencia predeterminada más práctica, ya que es breve, permisiva y fácil de reutilizar por otros en sus propios flujos de trabajo.

## Notas

- Las políticas y estándares gubernamentales son más sólidos que las noticias para el primer criterio.
- Las noticias y los incidentes del mundo real deben corroborar la importancia nacional, no establecerla.
- La calidad de las citas suele ser más persuasiva que el número bruto de citas.
- La prueba de finalización de la revisión es más sólida que los correos electrónicos de invitación.
- Para la presentación en línea, los nombres de los paquetes suelen ser más claros que los números de exhibición en papel.
- Los cargadores del USCIS a veces rechazan archivos PDF estructuralmente desordenados aunque el contenido sea correcto; los archivos PDF aplanados o híbridos suelen ser más fiables que el archivo merge original.
