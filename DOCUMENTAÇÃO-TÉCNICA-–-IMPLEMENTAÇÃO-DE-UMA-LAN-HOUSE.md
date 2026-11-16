**Welcome to the Overclock-Fight wiki!**

**1. Introdução**

Este documento tem como objetivo apresentar as etapas de desenvolvimento e implementação de uma LAN House, realizada por um grupo de alunos, utilizando 8 computadores clientes e 1 computador destinado a atuar como servidor.

O projeto foi desenvolvido utilizando equipamentos físicos, com o objetivo de construir uma estrutura de rede local funcional, organizada e otimizada para oferecer bom desempenho aos computadores.

Durante o desenvolvimento, foram realizadas atividades de preparação dos equipamentos, atualização de drivers, otimização do desempenho das máquinas e configuração do servidor utilizando o sistema operacional Windows Server.




**2. Objetivos do projeto**

O principal objetivo foi implementar uma infraestrutura de rede para uma LAN House, garantindo que os computadores estivessem preparados para utilização e apresentassem um bom desempenho.

Entre os objetivos específicos, destacam-se:

*Montar uma estrutura composta por 8 computadores clientes e 1 servidor.
*Preparar os computadores para utilização.
*Atualizar os drivers dos equipamentos.
*Otimizar as configurações dos computadores para obter o melhor desempenho possível.
*Instalar e utilizar o Windows Server no computador destinado ao servidor.
*Organizar a infraestrutura física da rede.
*Verificar o funcionamento dos equipamentos.

**3. Equipamentos utilizados**

Para a execução do projeto, foram utilizados os seguintes equipamentos:

Equipamento	Quantidade
Computadores clientes	8
Computador servidor	1
Switch de rede	A confirmar
Cabos Ethernet	A confirmar
Periféricos (teclado e mouse)	Conforme necessidade
Monitor	Conforme necessidade

Os oito computadores clientes foram destinados à utilização pelos usuários da LAN House, enquanto o servidor foi separado para desempenhar funções administrativas e de gerenciamento da infraestrutura.

**4. Montagem da estrutura física**

Inicialmente, foi realizada a organização dos computadores e dos equipamentos necessários para a implementação da LAN House.

Os oito computadores clientes foram posicionados e preparados para utilização. O computador servidor foi separado dos demais para receber a instalação e configuração do Windows Server.

Também foi considerada a organização dos cabos e das conexões de rede, buscando manter uma estrutura organizada e facilitar a manutenção dos equipamentos.

A estrutura proposta utiliza uma topologia estrela, na qual os computadores e o servidor se conectam a um switch central.

**5. Preparação e atualização dos computadores**

Após a organização física dos equipamentos, foi realizada a preparação dos computadores clientes.

Uma das principais atividades executadas pelo grupo foi a atualização dos drivers dos equipamentos.

Os drivers são programas responsáveis por permitir que o sistema operacional reconheça e utilize corretamente os componentes de hardware, como placas de vídeo, placas de rede, dispositivos de áudio e outros periféricos.

A atualização foi realizada com o objetivo de melhorar a compatibilidade entre o sistema operacional e os componentes físicos dos computadores.

**5.1 Atualização dos drivers**

Durante essa etapa, foram verificadas as versões dos drivers instalados e realizadas as atualizações necessárias.

Foram considerados principalmente os seguintes componentes:

Drivers de vídeo: para melhorar a compatibilidade e o funcionamento gráfico.
Drivers de rede: para garantir o funcionamento adequado da conexão com a rede local.
Drivers de áudio: para assegurar o funcionamento dos dispositivos de som.
Drivers de chipset: para melhorar a comunicação entre os componentes da placa-mãe.
Outros drivers necessários para o funcionamento dos equipamentos.

**5.2 Otimização do desempenho**

Além da atualização dos drivers, foram realizadas configurações nos computadores com o objetivo de obter o melhor desempenho possível.

A otimização buscou preparar as máquinas para oferecer uma experiência de utilização mais estável e eficiente.

Essa etapa teve como foco:

Melhorar o funcionamento geral do sistema operacional.
Reduzir possíveis problemas de compatibilidade.
Garantir que os componentes estivessem funcionando corretamente.
Evitar programas e processos desnecessários, quando aplicável.
Ajustar as configurações de desempenho dos equipamentos.
Com essas atividades, os computadores ficaram mais preparados para atender às necessidades de utilização da LAN House.


**6. Instalação e configuração do servidor**

Para o gerenciamento da infraestrutura, foi utilizado um computador dedicado como servidor, com o sistema operacional Windows Server.

O servidor foi separado dos computadores clientes para permitir a administração centralizada dos recursos e dos serviços da rede.

O Windows Server é um sistema operacional desenvolvido para ambientes de rede, oferecendo recursos que podem ser utilizados para administrar usuários, computadores, permissões e serviços.

Entre as possibilidades de utilização do servidor estão:

Gerenciamento de usuários.
Administração dos computadores da rede.
Compartilhamento de arquivos.
Gerenciamento de permissões.
Configuração de serviços de rede.
Administração centralizada do ambiente.
Observação: os serviços efetivamente instalados e configurados devem ser identificados e documentados de acordo com o que foi realizado pelo grupo.

**7. Estrutura de comunicação da rede**

A comunicação entre os computadores clientes e o servidor é realizada por meio da infraestrutura de rede local.

A proposta de organização utiliza um switch como equipamento central, permitindo que os oito computadores e o servidor estejam conectados à mesma rede.

Essa estrutura facilita a comunicação entre os dispositivos e possibilita a utilização dos serviços disponibilizados pelo servidor.


8. Testes e verificações
Após a preparação dos computadores e do servidor, devem ser realizados testes para verificar o funcionamento da estrutura.

Entre os principais pontos de verificação estão:

Inicialização correta dos oito computadores.
Funcionamento dos componentes de hardware.
Reconhecimento dos dispositivos pelos sistemas operacionais.
Funcionamento das placas de rede.
Conectividade entre os computadores.
Comunicação entre os computadores clientes e o servidor.
Funcionamento adequado do Windows Server.
Os resultados dos testes devem ser registrados para comprovar o funcionamento da estrutura implementada.]


**9. Testes e verificações**

Após a preparação dos computadores e do servidor, devem ser realizados testes para verificar o funcionamento da infraestrutura.
Os testes são importantes para identificar possíveis falhas e garantir que os equipamentos estejam operando corretamente.

**9.1 Teste de inicialização**
Verificar se os oito computadores clientes conseguem iniciar corretamente e carregar seus respectivos sistemas operacionais.

**9.2 Teste de hardware**
Verificar o funcionamento dos componentes físicos, incluindo memória RAM, armazenamento, placa de vídeo, teclado, mouse e monitor.

**9.3 Teste de conectividade**
Uma das maneiras de verificar a comunicação entre dispositivos é utilizar o comando ping.

Esse comando envia solicitações de comunicação para outro endereço IP e verifica se existe resposta.

Exemplo:

ping 192.168.10.2

Nesse exemplo, o computador tenta verificar a comunicação com o endereço IP do servidor apresentado na tabela de planejamento.
Caso exista resposta, isso indica que há comunicação IP entre os dispositivos, embora não comprove que todos os serviços do servidor estejam funcionando.

**9.4 Teste de comunicação com o servidor**
Verificar se os computadores clientes conseguem estabelecer comunicação com o servidor.

Caso existam serviços configurados, também devem ser realizados testes específicos para verificar o funcionamento do compartilhamento de arquivos, DNS, DHCP ou outros recursos utilizados.

**9.5 Registro dos resultados**
Os resultados devem ser registrados para documentar quais testes foram realizados e quais equipamentos apresentaram funcionamento adequado.


**10. Problemas encontrados e possíveis soluções**


Durante a implementação de uma infraestrutura de rede, podem surgir dificuldades relacionadas aos equipamentos, sistemas operacionais e conexões.

Alguns exemplos são:

Problemas de conexão: podem estar relacionados a cabos desconectados, portas defeituosas ou configurações incorretas de rede.

Drivers desatualizados: podem causar falhas no reconhecimento de componentes e problemas de compatibilidade.

Conflitos de endereço IP: acontecem quando dois dispositivos utilizam o mesmo endereço IP na rede.

Problemas de inicialização: podem estar relacionados a componentes físicos, armazenamento ou configurações do sistema.

Falhas de comunicação com o servidor: podem ocorrer por problemas de conectividade ou configurações inadequadas dos serviços.

A identificação correta da causa é fundamental para aplicar uma solução adequada.


**11. Importância do projeto para a área de TI**

O desenvolvimento da Overclock-Fight proporciona experiência prática em diferentes áreas da Tecnologia da Informação.

A montagem dos computadores permite compreender melhor os componentes físicos e suas funções.

A atualização dos drivers demonstra a importância da compatibilidade entre hardware e software.

A configuração do Windows Server apresenta conceitos de administração de sistemas e gerenciamento de redes.

Já a montagem da infraestrutura de rede permite compreender como diferentes dispositivos se comunicam e compartilham recursos.

Esses conhecimentos são importantes para a formação de profissionais que desejam atuar em áreas como suporte técnico, infraestrutura, redes de computadores e administração de sistemas.

**12. Conclusão**

O projeto Overclock-Fight teve como proposta desenvolver uma infraestrutura de LAN House utilizando oito computadores clientes e um computador servidor.

Durante o desenvolvimento, foram trabalhados conceitos relacionados à preparação de equipamentos, atualização de drivers, otimização de sistemas operacionais, organização física e comunicação em rede.

A utilização do Windows Server também permitiu estudar as possibilidades de gerenciamento centralizado de uma infraestrutura de TI.

Além do conhecimento técnico, o projeto proporcionou experiência prática de trabalho em equipe, organização e resolução de problemas.

Dessa forma, a Overclock-Fight representa uma aplicação prática dos conhecimentos adquiridos na área de Desenvolvimento de Sistemas e Tecnologia da Informação, demonstrando como diferentes equipamentos e serviços podem trabalhar em conjunto para formar uma infraestrutura de rede local.







