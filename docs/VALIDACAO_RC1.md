# Homologação Sprint 10
1. Preserve a pasta original. Extraia a RC1 em outra pasta, instale dependências e execute `python main.py`.
2. Execute `python verificar_banco.py` e registre a saída: integridade ok, nenhuma violação de FK, nenhuma quantidade inválida.
3. Execute `python -m unittest test_easystock test_ai_sprint09 test_sprint10 -v` e capture o resultado.
4. Login dos três perfis; confirme menus, acesso direto a URLs, bloqueios de escrita e logout.
5. Cadastre categoria/produto de teste, edite, faça entrada e saída, confirme saldo e histórico, teste saída excessiva e SKU duplicado. Exclua apenas registros de teste.
6. Abra Dashboard, Produtos, Categorias, Movimentações, Histórico, Análise e Usuários conforme perfil; gere PDF e CSV, teste filtros e IA Local (reposição, cobertura, abreviações).
7. Revise desktop e mobile 390×844, menu, formulários, rolagem das tabelas e chatbot. Capture evidências reais.
8. Após aprovação, copie código e documentação para a pasta original preservando .git, banco, relatórios e venv. Faça commit e push. Não publique bancos, backups, senhas ou ambientes virtuais.

Pendência conhecida: OpenAI Cloud sem homologação ponta a ponta por créditos. A RC1 não deve ser declarada aprovada antes dos testes no ambiente Windows.
