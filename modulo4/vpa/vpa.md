## VPA - Vertical Pod Autoescaler
Funciona de maneira inversa do HPA, pois Aumenta ou diminui CPU e memória dos Pods existentes, ajustando suas solicitações de recursos.

O VPA possui três componentes principais:
- Recommender: analisa o histórico de consumo e calcula recomendações.
- Updater: verifica se os Pods precisam ser atualizados.
- Admission Controller: aplica as recomendações quando novos Pods são criados.

Para utilizá-lo, devemos clonar o repo git:
```
git clone https://github.com/kubernetes/autoscaler.git
```
Depois, executamos o arquivo vpa.sh no caminho:
```
cd autoscaler/vertical-pod-autoscaler/hack
./vpa-up.sh
```