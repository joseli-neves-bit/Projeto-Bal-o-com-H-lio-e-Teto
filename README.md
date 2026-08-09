# Projeto: Balão com Hélio e Teto

Este projeto faz parte do curso de Simulações Naturais na Khan Academy.  
Ele simula um balão cheio de hélio que sobe suavemente até o teto da sala.  
Quando o balão encosta no teto, sua velocidade é invertida, criando o efeito de quicar.  

## Conceitos aplicados
- **Vetores (`PVector`)** para posição, velocidade e aceleração.  
- **Força constante** simulando o hélio empurrando o balão para cima.  
- **Verificação de bordas** considerando o topo do balão (`position.y - height/2`).  
- **Inversão de velocidade** para simular o impacto no teto.  

## Código completo

```javascript
var Balloon = function() {
    this.mass = 1;
    this.height = 100;
    this.width = 70;
    this.position = new PVector(width/2, height-this.height/2-10);
    this.velocity = new PVector(0, 0);
    this.acceleration = new PVector(0, 0);
};
  
Balloon.prototype.applyForce = function(force) {
    var f = PVector.div(force, this.mass);
    this.acceleration.add(f);
};
  
Balloon.prototype.update = function() {
    this.velocity.add(this.acceleration);
    this.position.add(this.velocity);
    this.acceleration.mult(0);
};

Balloon.prototype.display = function() {
    stroke(0);
    strokeWeight(2);
    fill(255, 0, 0);
    line(this.position.x, this.position.y, this.position.x, this.position.y + this.height*2);
    ellipse(this.position.x, this.position.y, this.width, this.height);
};

Balloon.prototype.checkEdges = function() {
    // Verifica o topo do balão
    if (this.position.y - this.height/2 < 0) {
        this.position.y = this.height/2;
        this.velocity.y *= -1; // 🎈 quica no teto
    }
};

var m = new Balloon(); 

draw = function() {
    background(224, 224, 224);

    // Força de hélio (para cima)
    var helium = new PVector(0, -0.05);
    m.applyForce(helium);

    m.update();
    m.display();
    m.checkEdges();
};
