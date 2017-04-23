# POSSIVEIS CONTEUDO DO JOGO, ANOTAÇÕES PARA OS DESENVOLVEDORES.


* S01: Sistema de dano de npcs
* S02: Sistema de dano por fogo - feito
* S03: Sistema de dano por objetos
* S04: HUD de vida e mana
* S05: HUD de skills
* S06: HUD de atributos do personagem
* S07: Sistema de experiencia, quando um personagem mata um inimigo ele recebe uma quantidade determinada de XP, cada level terá uma quantidade de xp que deverá ser preenchida para alcançar o próximo level.
* S08: Sistema de progressbar diminuir junto coma vida - feito.
* S09: Sistema de pesca
* S10: Menu inicial
* S11: Menu de criação de personagem
* S12: Menu de seleção de personagem
* S13: Sistema de equipar items
* S14: Quando um personagem perder a vida até 0, ele poderá continuar lutando até que seja derrubado por um inimigo, inicialmente chegando a 0, ja morre, pois é necessário a animação de cair para se ter 100% desse sistema, mas ao morrer o personagem poderá renascer com corações, se sua quantidade de corações for igual a 0, ele não poderá mais renascer a não ser que compre mais corações na loja cash, quando o personagem morrer definitivamente, será spawnado uma cruz no lugar onde ele morreu, e sempre que ele passar por cima, terá a opção de comprar corações.
*      Para se fazer esse sistema é só verificar se a vida é = 0, se for, será utilizado o spawn emiter location para criar um objeto na localização do corpo do personagem.