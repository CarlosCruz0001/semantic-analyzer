# Semantic Analyzer — MVP 0.1

Protótipo acadêmico para análise exploratória de textos em português, com Stanza,
adaptador para Open Multilingual WordNet (NLTK/OMW) e adaptador local para FrameNet Brasil.

## Requisitos
- Python 3.10+
- Node.js 18+

## Backend
```bash
cd backend
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
python -c "import stanza; stanza.download('pt')"
python -c "import nltk; nltk.download('wordnet'); nltk.download('omw-1.4')"
uvicorn app.main:app --reload
```
API: http://localhost:8000/docs

## Frontend
Em outro terminal:
```bash
cd frontend
npm install
npm run dev
```
Abra http://localhost:5173

## Limitações conhecidas
1. WordNet: a cobertura em português deve ser verificada no recurso OMW instalado.
   A ausência de synset não prova ausência do sentido na língua.
2. FrameNet: o adaptador lê um arquivo local normalizado `backend/app/data/framenet_pt.json`.
   O projeto não baixa nem redistribui dados da FrameNet automaticamente. Verifique acesso,
   licença e formato dos dados com a FrameNet Brasil antes de importar.
3. WSD: ainda não há desambiguação contextual. Vários synsets podem ser exibidos para um lema.
4. Frame element identification: ainda não há atribuição automática dos participantes aos
   elementos de frame. Os elementos aparecem como não identificados até existir um módulo
   validado para essa tarefa.
5. O grafo mostra relações lexicais retornadas e associações lexicais com frames; não representa
   ainda uma análise semântica completa da sentença.

## Próximas etapas acadêmicas
- Importador reproduzível da FrameNet Brasil com IDs, versão, licença e proveniência.
- Desambiguador lexical (WSD) avaliado em corpus anotado.
- Identificação de frames e elementos de frame.
- Avaliação com anotação humana, precisão, revocação e F1.
- Exportação CSV/JSON/CoNLL e registro da versão dos recursos.
# semantic-analyzer
