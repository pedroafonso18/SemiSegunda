# Single Page Application (SPA)

Uma SPA (Single Page Application) é uma aplicação web que carrega uma única página HTML e atualiza a interface dinamicamente no cliente (navegador) sem recarregar toda a página. A lógica de navegação, renderização e interação é feita via JavaScript, consumindo APIs para dados.

Principais características:
- Carregamento inicial maior, interações subsequentes rápidas.
- Navegação via manipulação do histórico (History API / hash).
- Renderização no cliente; pode usar SSR/SSG para melhorar SEO e performance.
- Estado do aplicativo mantido no cliente (p. ex. Redux, Vuex, Zustand).

Vantagens:
- Experiência fluida, menos round-trips ao servidor.
- Interfaces ricas e responsivas.

Desvantagens:
- SEO e tempo até conteúdo visível (FCP) podem ser piores sem SSR/SSG.
- Complexidade de estado e roteamento.

Soluções comuns:
- Server-Side Rendering (SSR) ou pré-rendering.
- Hydration (renderizar no servidor e ativar no cliente).
- Code-splitting e lazy-loading para reduzir bundle inicial.

Exemplos de frameworks: React, Vue, Angular, Svelte.

---

# Principais métodos de Array (JavaScript)

Abaixo os métodos mais usados com explicação curta e exemplo.

- forEach(callback)
    - Itera sobre elementos; não retorna um novo array (útil para efeitos colaterais).
    - Ex: 
        ```js
        [1,2,3].forEach(x => console.log(x));
        ```

- map(callback)
    - Transforma cada elemento e retorna um novo array com os resultados.
    - Ex:
        ```js
        [1,2,3].map(x => x * 2); // [2,4,6]
        ```

- filter(callback)
    - Filtra elementos que satisfazem a condição e retorna um novo array.
    - Ex:
        ```js
        [1,2,3,4].filter(x => x % 2 === 0); // [2,4]
        ```

- reduce(callback, initialValue)
    - Reduz o array a um único valor acumulado (soma, objeto, etc.).
    - Ex:
        ```js
        [1,2,3].reduce((acc, x) => acc + x, 0); // 6
        ```

- find(callback)
    - Retorna o primeiro elemento que satisfaz a condição ou undefined.
    - Ex:
        ```js
        [1,2,3].find(x => x > 1); // 2
        ```

- findIndex(callback)
    - Retorna o índice do primeiro elemento que satisfaz a condição ou -1.
    - Ex:
        ```js
        [1,2,3].findIndex(x => x === 2); // 1
        ```

- some(callback)
    - Retorna true se ao menos um elemento satisfaz a condição.
    - Ex:
        ```js
        [1,2,3].some(x => x > 2); // true
        ```

- every(callback)
    - Retorna true se todos os elementos satisfazem a condição.
    - Ex:
        ```js
        [1,2,3].every(x => x > 0); // true
        ```

- includes(value)
    - Verifica se o array contém o valor (usa igualdade estrita).
    - Ex:
        ```js
        [1,2,3].includes(2); // true
        ```

- indexOf(value)
    - Retorna o índice da primeira ocorrência ou -1.
    - Ex:
        ```js
        [1,2,3].indexOf(2); // 1
        ```

- push(...items)
    - Adiciona itens ao fim e retorna o novo length.
    - Ex:
        ```js
        const a = [1]; a.push(2); // a = [1,2]
        ```

- pop()
    - Remove e retorna o último elemento.
    - Ex:
        ```js
        const a = [1,2]; a.pop(); // 2, a = [1]
        ```

- unshift(...items)
    - Adiciona itens no início e retorna o novo length.
    - Ex:
        ```js
        [1].unshift(0); // [0,1]
        ```

- shift()
    - Remove e retorna o primeiro elemento.
    - Ex:
        ```js
        const a = [1,2]; a.shift(); // 1, a = [2]
        ```

- slice(start, end)
    - Retorna uma cópia rasa de uma parte do array (não muta).
    - Ex:
        ```js
        [1,2,3,4].slice(1,3); // [2,3]
        ```

- splice(start, deleteCount, ...items)
    - Altera o array removendo/substituindo/adicionando elementos (muta).
    - Ex:
        ```js
        const a = [1,2,3]; a.splice(1,1,9); // a = [1,9,3]
        ```

- concat(...arrays)
    - Junta arrays e retorna um novo array.
    - Ex:
        ```js
        [1].concat([2,3]); // [1,2,3]
        ```

- join(separator)
    - Concatena elementos em string usando separador.
    - Ex:
        ```js
        [1,2,3].join('-'); // "1-2-3"
        ```

- sort([compareFn])
    - Ordena o array in-place; sem compareFn converte para strings.
    - Ex:
        ```js
        [3,1,2].sort(); // [1,2,3] (cuidado com strings)
        ```

- reverse()
    - Inverte a ordem dos elementos (muta).
    - Ex:
        ```js
        [1,2,3].reverse(); // [3,2,1]
        ```

- flat(depth = 1)
    - Achata arrays aninhados até a profundidade dada.
    - Ex:
        ```js
        [1,[2,[3]]].flat(); // [1,2,[3]]
        ```

- flatMap(callback)
    - Aplica map e achata um nível do resultado.
    - Ex:
        ```js
        [1,2].flatMap(x => [x, x*2]); // [1,2,2,4]
        ```

- fill(value, start?, end?)
    - Preenche o array com um valor (muta).
    - Ex:
        ```js
        new Array(3).fill(0); // [0,0,0]
        ```

- copyWithin(target, start, end?)
    - Copia parte do array para outra posição no mesmo array (muta).
    - Ex:
        ```js
        [1,2,3,4].copyWithin(0,2); // [3,4,3,4]
        ```

Esses são os métodos mais úteis no dia a dia. Para operações imutáveis prefira map/filter/concat/slice; para mutações diretas use push/pop/splice, etc.
