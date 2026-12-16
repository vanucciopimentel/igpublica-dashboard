# Painel de Gestão - Agrestina

Dashboard estático hospedado no GitHub Pages, com projetos, indicadores,
responsáveis e servidores sincronizados em tempo real pelo Cloud Firestore.
O acesso ao painel e às gravações é restrito às contas Google autorizadas.

## Configuração do Firebase

1. No Firebase Console, crie/ative um banco Cloud Firestore.
2. Em **Authentication → Sign-in method**, habilite o provedor Google.
3. Em **Authentication → Settings → Authorized domains**, adicione
   `vanucciopimentel.github.io`.
4. Publique as regras de `firestore.rules` no Firestore (aba **Rules**).
   As regras permitem acesso apenas aos e-mails listados em
   `firebase-config.js` e `firestore.rules`; mantenha as duas listas iguais.
5. Confira a configuração do app Web em `firebase-config.js`.

O arquivo de configuração do Firebase Web é enviado junto com a página; a
segurança dos dados depende das regras do Firestore e da autenticação, não de
esconder a API key.

Na primeira autenticação, se o documento `dashboards/main` ainda não existir,
os dados locais do navegador são usados para inicializá-lo. Depois disso, o
Firestore passa a ser a fonte dos dados e as mudanças são sincronizadas entre
sessões autenticadas.

Os dados existentes são mantidos no ano de 2027. Use o seletor de ano no
cabeçalho para alternar entre anos; **Novo ano** cria o próximo ano sem dados,
mantendo os registros dos anos anteriores.

## Dados e uso

Use **Novo projeto** para cadastrar projetos e **Gerenciar dados** para editar
projetos, indicadores, responsáveis e servidores. Também é possível filtrar os
projetos por status, texto e responsável.
Na aba **Finanças**, registre despesas com pessoal mês a mês e valores previstos
de emendas por deputado; os gráficos e o total são atualizados automaticamente
e ficam associados ao ano selecionado.

Para uso local, sirva a pasta por HTTP (por exemplo, `python3 -m http.server`)
e abra a página pelo endereço local. O login Google exige que o domínio usado
esteja listado entre os domínios autorizados do Firebase.

## Uso local

Abra `index.html` em um navegador. Mantenha `igpublica-marca.png` na mesma pasta.

## Publicação

O GitHub Pages publica automaticamente os arquivos enviados à branch `main`.
