<div align="center">
  <img src="assets/icon.png" alt="SupraPDF Studio" width="120" height="120" />
  <h1>SupraPDF Studio</h1>
  <p><strong>Official Public Releases & Binary Distribution</strong></p>

  <p>
    <a href="https://github.com/juacortesva/suprapdf-studio-releases/releases/tag/v1.1.1"><img src="https://img.shields.io/badge/Release-v1.1.1%20Onyx-22C55E?style=for-the-badge&logo=windows" alt="Release" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0--only-blue?style=for-the-badge" alt="License GNU AGPL-3.0-only" /></a>
    <a href="https://github.com/juacortesva/suprapdf-studio-releases/releases"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-0078D6?style=for-the-badge&logo=windows11" alt="Platform" /></a>
    <a href="https://github.com/juacortesva/suprapdf-studio-releases"><img src="https://img.shields.io/badge/Privacy-100%25%20Offline%20%2F%20Air--Gapped-10B981?style=for-the-badge" alt="Offline" /></a>
  </p>
</div>

---

Repositorio oficial y portal público de distribución de binarios certificados de **SupraPDF Studio**, la suite integral de productividad documental para Windows diseñada para la soberanía absoluta de datos y ejecución local desacoplada.

> **Código fuente y alcance de este repositorio:** El código fuente oficial de SupraPDF Studio se encuentra en [**juacortesva/SupraPDF_Studio**](https://github.com/juacortesva/SupraPDF_Studio) bajo licencia **GNU AGPL-3.0-only**. Este repositorio (`suprapdf-studio-releases`) se utiliza exclusivamente para la publicación de releases oficiales, paquetes portables `.zip`, sumas de verificación (checksums) e [Issues](https://github.com/juacortesva/suprapdf-studio-releases/issues).

---

## 📥 Descargas Oficiales — Versión 1.1.1 "Onyx" (2026)

| Formato de Distribución | Tamaño | Arquitectura | Enlace de Descarga Directa |
| :--- | :--- | :--- | :--- |
| **Instalador Oficial (Setup)** | 111.98 MB | Windows x64 | [⬇ Descargar Setup (`.exe`)](https://github.com/juacortesva/suprapdf-studio-releases/releases/download/v1.1.1/SupraPDF_Studio_Setup_v1.1.1_Onyx.exe) |
| **Paquete Portable (.zip)** | 162.26 MB | Windows x64 | [⬇ Descargar Portable (`.zip`)](https://github.com/juacortesva/suprapdf-studio-releases/releases/download/v1.1.1/SupraPDF_Studio_v1.1.1_Onyx_Portable.zip) |

---

## 🔒 Sumas de Verificación e Integridad (SHA-256 Checksums)

Para verificar la integridad criptográfica y autenticidad de los archivos descargados, compare el hash generado localmente mediante PowerShell (`Get-FileHash -Algorithm SHA256 <archivo>`) con los valores oficiales certificados:

| Archivo de Release | Tamaño | Hash SHA-256 Verificado |
| :--- | :--- | :--- |
| `SupraPDF_Studio_Setup_v1.1.1_Onyx.exe` | 111.98 MB | `169B64A0D0BBC10DCC0D0853F84A717C57D8EEFEE53A0A58C95E5BB01175B5E9` |
| `SupraPDF_Studio_v1.1.1_Onyx_Portable.zip` | 162.26 MB | `9AD246673C3FE8B965EE007B72AD2B35DA397D77C9069D2230711047534DAF02` |

### Verificación rápida en PowerShell:
```powershell
# Para el instalador Setup:
(Get-FileHash .\SupraPDF_Studio_Setup_v1.1.1_Onyx.exe -Algorithm SHA256).Hash -eq "169B64A0D0BBC10DCC0D0853F84A717C57D8EEFEE53A0A58C95E5BB01175B5E9"

# Para la versión Portable:
(Get-FileHash .\SupraPDF_Studio_v1.1.1_Onyx_Portable.zip -Algorithm SHA256).Hash -eq "9AD246673C3FE8B965EE007B72AD2B35DA397D77C9069D2230711047534DAF02"
```

---

## 🚀 Novedades de la Versión 1.1.1 "Onyx"

- **Migración Legal y Cumplimiento (`GNU AGPL-3.0-only`, `ADR-023`):** Migración formal a `GNU AGPL-3.0-only`, eliminación de `bin/tesseract/` (~58.2 MB) y `terms_*.txt`, inclusión de `THIRD_PARTY_NOTICES.md` y `PRIVACY.md`, y transparencia sobre el ping anónimo único del instalador de Windows (app 100% offline).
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
