# David Alejandro Bustamante (`korasonar`)

**Analista de datos** · Necochea / Quequén, Buenos Aires, Argentina

Labs públicos, no sistemas de un cliente.

Python y SQL auditan al modelo: esquema, citas y cuentas. El LLM solo ordena texto sucio, y solo si hay API key. La demo de compras en el navegador no llama a un modelo.

- **Lab de compras (sin modelo en el navegador):** [korasonar.github.io/auditor.html](https://korasonar.github.io/auditor.html)
- **Otros labs:** [korasonar.github.io](https://korasonar.github.io)
- **LinkedIn:** [linkedin.com/in/davidbustamante-ar](https://www.linkedin.com/in/davidbustamante-ar/)

---

## Qué hacen los labs

```mermaid
flowchart TD
    subgraph Ingestion["1. Entradas"]
        A1["Series macro (DFF, DXY, WALCL)"]
        A2["Notas financieras"]
        A3["Texto de OC + remito + factura"]
    end

    subgraph Core["2. Extracción"]
        B1["Python 3.11+ stdlib"]
        B2["Gemini, solo con API key"]
    end

    subgraph Gates["3. Controles que no confían en el modelo"]
        C1["Esquema y aritmética"]
        C2["Cita o abstención"]
        C3["unittest en GitHub Actions"]
    end

    subgraph Surfaces["4. Labs públicos"]
        D1["korasonar.github.io"]
        D2["auditor.html, sin modelo en el navegador"]
        D3["Archivos SQL y un libro de Tableau"]
    end

    A1 --> B1 --> C1
    A2 --> B2 --> C2
    A3 --> B2 --> C1
    C1 --> C3
    C2 --> C3
    C3 --> D1
    C3 --> D2
    C3 --> D3
