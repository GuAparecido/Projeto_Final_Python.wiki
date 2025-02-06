# Comandos utilizados
`import` 
Utilizado para importar bibliotecas necessárias.

`requests.get`
Vindo da biblioteca requests importada anteriormente, esse é um comando para a chamada da API, realiza a requisição.

`ts = str(int(time.time()))`
Retorna o tempo atual em segundos, converte para inteiro e após realiza a conversão para string

`string_to_hash`
Solicitado pela API, uma string formada do ts e das chaves da API.

`hash_value`
Criptografia hash para utilizar nos parâmetros da API

`params`
Parâmetro utilizado na chamada da API que possui as informações necessárias como chave, ts, hash e limit de requisições.

`.status_code`
Retorna o status da requisição da API

`.join`
Método utilizado para juntar os itens de uma string usando um caracter como separador.

`sqlite3.connect()`
Comando utilizado para criar uma conexão e um banco sqlite.

`conn.cursor()`
Comando utilizado para definir o cursor que será chamado para realizar os comandos do sqlite3.

`cursor.execute('')`
Executa um comando SQL.

`table.upper()`
Torna a table totalmente maiúscula, utilizado como validação para que a escrita possa ser "table, Table, TABLE".

`pd.read_sql()`
Realiza um comando SQL através do pandas passando o comando e o banco como parâmetro.

`pd.read.to_csv()`
Transforma o arquivo que criamos em CSV, o ".sep = ;" é um parâmetro que define o formato para Excel.

`.split()`
Separa um string em uma lista de substrings a partir de um caracter.

`.explode()`
Esse método converte cada elemento da coluna especificada em uma linha.

`.reset_index(drop=True)`
Esse método permite que você redefina o índice de volta para os índices padrões 0, 1, 2. Por padrão mantém os antigos quando (drop = true).
