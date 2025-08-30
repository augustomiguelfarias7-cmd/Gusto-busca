# buscador_do_zero.py
import requests
from bs4 import BeautifulSoup
from collections import defaultdict

# Crawler simples: pega links da página inicial
def crawler(seed_urls, max_pages=5):
    visited = set()
    to_visit = list(seed_urls)
    pages = {}

    while to_visit and len(pages) < max_pages:
        url = to_visit.pop(0)
        if url in visited:
            continue
        visited.add(url)

        try:
            r = requests.get(url, timeout=5)
            soup = BeautifulSoup(r.text, "html.parser")
            text = soup.get_text()
            pages[url] = text

            # pega links da página
            for link in soup.find_all('a', href=True):
                absolute_link = link['href']
                if absolute_link.startswith("http"):
                    to_visit.append(absolute_link)

        except Exception as e:
            print(f"Erro ao acessar {url}: {e}")

    return pages

# Indexador: cria índice invertido
def indexar(pages):
    index = defaultdict(set)
    for url, text in pages.items():
        palavras = text.lower().split()
        for palavra in palavras:
            index[palavra].add(url)
    return index

# Busca no índice
def buscar(query, index):
    palavras = query.lower().split()
    resultados = None
    for palavra in palavras:
        if palavra in index:
            if resultados is None:
                resultados = index[palavra].copy()
            else:
                resultados &= index[palavra]
        else:
            resultados = set()
            break
    return resultados if resultados else set()

# --- Exemplo de uso ---
if __name__ == "__main__":
    seeds = ["https://example.com"]  # suas URLs iniciais
    print("Rastreando páginas...")
    paginas = crawler(seeds)
    print("Indexando páginas...")
    indice = indexar(paginas)

    while True:
        consulta = input("Digite sua pesquisa (ou 'sair' para encerrar): ")
        if consulta.lower() == 'sair':
            break
        res = buscar(consulta, indice)
        print(f"Resultados encontrados: {res if res else 'Nenhum resultado'}\n")
