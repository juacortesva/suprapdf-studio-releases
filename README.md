<div align="center">
  <img src="assets/icon.png" alt="SupraPDF Studio" width="120" height="120" />
  <h1>SupraPDF Studio</h1>
  <p><strong>Official Public Releases & Binary Distribution</strong></p>

  <p>
    <a href="https://github.com/juacortesva/suprapdf-studio-releases/releases/tag/v1.1.2"><img src="https://img.shields.io/badge/Release-v1.1.2%20Onyx-22C55E?style=for-the-badge&logo=windows" alt="Release" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0--only-blue?style=for-the-badge" alt="License GNU AGPL-3.0-only" /></a>
    <a href="https://github.com/juacortesva/suprapdf-studio-releases/releases"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-0078D6?style=for-the-badge&logo=windows11" alt="Platform" /></a>
    <a href="https://github.com/juacortesva/suprapdf-studio-releases"><img src="https://img.shields.io/badge/Privacy-100%25%20Offline%20%2F%20Air--Gapped-10B981?style=for-the-badge" alt="Offline" /></a>
  </p>
</div>

---

Repositorio oficial y portal público de distribución de binarios certificados de **SupraPDF Studio**, la suite integral de productividad documental para Windows diseñada para la soberanía absoluta de datos y ejecución local desacoplada.

> **Código fuente y alcance de este repositorio:** El código fuente oficial de SupraPDF Studio se encuentra en [**juacortesva/SupraPDF_Studio**](https://github.com/juacortesva/SupraPDF_Studio) bajo licencia **GNU AGPL-3.0-only**. Este repositorio (`suprapdf-studio-releases`) se utiliza exclusivamente para la publicación de releases oficiales, paquetes portables `.zip`, sumas de verificación (checksums) e [Issues](https://github.com/juacortesva/suprapdf-studio-releases/issues).

---

## 📥 Descargas Oficiales — Versión 1.1.2 "Onyx" (12/2026)

| Formato de Distribución | Tamaño | Arquitectura | Enlace de Descarga Directa |
| :--- | :--- | :--- | :--- |
| **Instalador Oficial (Setup)** | 112.29 MB | Windows x64 | [⬇ Descargar Setup (`.exe`)](https://github.com/juacortesva/suprapdf-studio-releases/releases/download/v1.1.2/SupraPDF_Studio_Setup_v1.1.2_Onyx.exe) |
| **Paquete Portable (.zip)** | 162.71 MB | Windows x64 | [⬇ Descargar Portable (`.zip`)](https://github.com/juacortesva/suprapdf-studio-releases/releases/download/v1.1.2/SupraPDF_Studio_v1.1.2_Onyx_Portable.zip) |
| **Checksums SHA-256** | — | Texto plano | [⬇ Descargar `SHA256SUMS_v1.1.2.txt`](https://github.com/juacortesva/suprapdf-studio-releases/releases/download/v1.1.2/SHA256SUMS_v1.1.2.txt) |

---

## 🔒 Sumas de Verificación e Integridad (SHA-256 Checksums)

Para verificar la integridad criptográfica y autenticidad de los archivos descargados, compare el hash generado localmente mediante PowerShell (`Get-FileHash -Algorithm SHA256 <archivo>`) con los valores oficiales certificados:

| Archivo de Release | Tamaño | Hash SHA-256 Verificado |
| :--- | :--- | :--- |
| `SupraPDF_Studio_Setup_v1.1.2_Onyx.exe` | 112.29 MB (117,741,026 bytes) | `A7FB7A1F59B72266888EF996D7B7399F59DD6C13A015FA9FA6A8C2228373BD58` |
| `SupraPDF_Studio_v1.1.2_Onyx_Portable.zip` | 162.71 MB (170,613,070 bytes) | `C49DE0638AB4DD09BCBC5BAFD40DE7697E64825855A737D6B2F41AB07E5CF955` |

### Verificación rápida en PowerShell:
```powershell
# Para el instalador Setup:
(Get-FileHash .\SupraPDF_Studio_Setup_v1.1.2_Onyx.exe -Algorithm SHA256).Hash -eq "A7FB7A1F59B72266888EF996D7B7399F59DD6C13A015FA9FA6A8C2228373BD58"

# Para la versión Portable:
(Get-FileHash .\SupraPDF_Studio_v1.1.2_Onyx_Portable.zip -Algorithm SHA256).Hash -eq "C49DE0638AB4DD09BCBC5BAFD40DE7697E64825855A737D6B2F41AB07E5CF955"
```

---

## 🚀 Novedades de la Versión 1.1.2 "Onyx" (Oleada B · `B0–B4.5`)

- **Impresión Directa, Miniaturas y Protección Anti-Sobrescritura:** Impresión directa (`Ctrl+P`), miniaturas progresivas proporcionales sobre fondo blanco y protección global anti-sobrescritura `(1)`, `(2)`.
- **Entrada, Conversión y Fusión:** Carpeta de entrada predeterminada con autoguardado en `SettingsPanel`, controles Imagen → PDF inline y modo PDFs individuales + `×` por fila en `ConvertPanel` y `MergePanel`.
- **`EditorPanel`:** `QScrollArea` en pestañas, cinta responsiva (`⋯`) y miniaturas tipo PowerPoint colapsables a listón vertical.
- **`SplitPanel` y `HistoryPanel`:** `SplitPanel` (`QFrame` sin superposición) y `HistoryPanel` (botones `30×30` alineados, fix real de `Limpiar Historial` y fix de fuga de `QMenu`).
- **`AIChatPanel` (`#16`):** Panel de Chats colapsable desde la izquierda, botones solo-icono con tooltips en 6 idiomas, elisión responsiva con `…` y refresco de tema en burbuja de bienvenida.
- **Rendimiento de Temas y Pulido UI (`ADR-024`):** Optimización drástica del cambio de tema (`~7.1–9.7 s` → `~1.2 s` / `~0.4 s` en arranque fresco), fix de contraste inicial en `HomePanel`, nuevo `OnyxComboPopup` vectorial (`ADR-024`) y `QComboBox::drop-down` transparente continuo.
- **Licencia y Privacidad (`GNU AGPL-3.0-only`, `ADR-023`):** App 100% offline (con nota transparente sobre el ping único anónimo del instalador de Windows) y documentación en [PRIVACY.md](https://github.com/juacortesva/SupraPDF_Studio/blob/main/PRIVACY.md) y [THIRD_PARTY_NOTICES.md](https://github.com/juacortesva/SupraPDF_Studio/blob/main/THIRD_PARTY_NOTICES.md).

---

## 🗂️ Versiones Anteriores (Histórico)

### Versión 1.1.1 "Onyx" (2026) — [Ver Release](https://github.com/juacortesva/suprapdf-studio-releases/releases/tag/v1.1.1)

| Archivo de Release | Tamaño | Hash SHA-256 Verificado | Enlace Directo |
| :--- | :--- | :--- | :--- |
| `SupraPDF_Studio_Setup_v1.1.1_Onyx.exe` | 111.98 MB | `169B64A0D0BBC10DCC0D0853F84A717C57D8EEFEE53A0A58C95E5BB01175B5E9` | [⬇ Setup (`.exe`)](https://github.com/juacortesva/suprapdf-studio-releases/releases/download/v1.1.1/SupraPDF_Studio_Setup_v1.1.1_Onyx.exe) |
| `SupraPDF_Studio_v1.1.1_Onyx_Portable.zip` | 162.26 MB | `9AD246673C3FE8B965EE007B72AD2B35DA397D77C9069D2230711047534DAF02` | [⬇ Portable (`.zip`)](https://github.com/juacortesva/suprapdf-studio-releases/releases/download/v1.1.1/SupraPDF_Studio_v1.1.1_Onyx_Portable.zip) |

- **Migración Legal y Cumplimiento (`GNU AGPL-3.0-only`, `ADR-023`):** Migración formal a `GNU AGPL-3.0-only`, eliminación de `bin/tesseract/` (~58.2 MB) y `terms_*.txt`, inclusión de `THIRD_PARTY_NOTICES.md` y `PRIVACY.md`, y transparencia sobre el ping anónimo único del instalador (app 100% offline).
- **Correcciones en `ViewerPanel`:** Ciclo de vida de rotación `90°→180°→270°→0°` con liberación de handle en Windows, limpieza de archivos temporales y eliminación del warning de `QPdfSearchModel`.
- **Mejoras en `HomePanel`:** `Recent Activity` alineado con `HistoryRepository`, nuevo catálogo compartido `utils/tool_catalog.py` y corrección de contraste/botones en `QMessageBox` para tema claro.
- **Mejoras en `AIChatPanel`:** Adjuntos acumulativos con deduplicación, chips removibles en 2 filas con scroll y actualización en caliente de la burbuja de bienvenida al cambiar de tema.
- **Limpieza y Calidad:** Eliminación de 2 tests obsoletos de `bin/tesseract/` y retiro de `scripts/provision_tesseract.py` (suite consolidada: 284 passed, 0 failed).

---

## 🛡️ Compromiso de Privacidad Absoluta (100% Offline / Air-Gapped)

- **Ejecución Offline y Privacidad:** La aplicación funciona completamente offline sin transmitir documentos ni telemetría de uso a servidores remotos. Únicamente el instalador de Windows envía un evento anónimo de instalación (`installer_completed`, sin PII).
- **Procesamiento Exclusivo en CPU/RAM Local:** Todas las operaciones (NLU, compresión, extracción, criptografía y renderizado) se procesan estrictamente en la memoria del dispositivo.
- **Aislamiento Seguro:** Totalmente apto para operar en redes cerradas, entornos corporativos restringidos y estaciones de trabajo desconectadas (*Air-Gapped*).

---

## 📄 Licencia

SupraPDF Studio se distribuye bajo la licencia **GNU AGPL-3.0-only** ([LICENSE](LICENSE) · [GNU AGPL v3.0](https://www.gnu.org/licenses/agpl-3.0.txt)). El código fuente está disponible en [juacortesva/SupraPDF_Studio](https://github.com/juacortesva/SupraPDF_Studio). Copyright © 2026 Juan David Cortés Vaca.
