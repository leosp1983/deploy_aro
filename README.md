**Objetivo**
-------------

- Playbook para realizar o deploy do Azure Red Hat Openshfit (ARO)

=======================================================================

**Ambiente**
-------------

- [x] Azure

=======================================================================

**Funções**
-------------

- [x] Cria o resource group;
- [x] Cria a service principal;
- [x] Faz o deploy do ARO
- [x] Configura o DNS;
- [x] Configura o LDAP.

=======================================================================

**Como funciona**
-------------

- `aro.yml`: orquestra o fluxo completo — cria/deleta o resource group (`rgcreate`/`rgdelete`), cria a aplicação e service principal no Azure AD (`appsp`), faz o deploy do cluster ARO (`aro`), registra os DNS do console/API (`dns`) e configura a sincronização de grupos do LDAP e o OAuth (`ad`, via os manifestos em `templates/`).
- `roles/aro`: espera o console ficar acessível, autentica no cluster com a conta `kubeadmin` padrão, aplica os manifestos de LDAP (sync, secrets, configmap, OAuth), promove uma conta admin nomeada a cluster-admin e **remove a conta `kubeadmin` padrão** ao final.
- `templates/ldap-*.yaml`: recursos Kubernetes/OpenShift para sincronizar grupos do AD via LDAP e configurar o LDAP como provedor de identidade OAuth do cluster.

**Variáveis**
-------------

Ver `group_vars/all.example.yml` para o modelo completo: credenciais do service principal Azure, credenciais da conta admin do OCP, credenciais do AD, e as credenciais do LDAP (`ldap_bind_password`, `htpasswd_admin_hash`).

=======================================================================

**Segurança**
-------------

Este projeto segue o mesmo padrão de exposição já encontrado em `create-aro`/`create-dr-aro` (migrados em uma sessão anterior) — praticamente os mesmos tipos de achados reaparecem aqui:

- **A senha real de bind do LDAP** estava presente de duas formas no repositório: em texto plano (`stringData.bind_password`) em um manifesto, e codificada em base64 (mas ainda reversível trivialmente) em outro. Ambas convertidas na variável `ldap_bind_password`. **Recomenda-se rotacionar essa senha.**
- **Um hash bcrypt real da senha do usuário `admin` local** (formato htpasswd), codificado em base64 dentro de um Secret do OpenShift — convertido para ser montado dinamicamente a partir da variável `htpasswd_admin_hash` (o hash em si, sem a senha original, mas ainda assim um artefato sensível pois pode ser alvo de quebra offline). **Recomenda-se trocar a senha do usuário admin e gerar um novo hash.**
- **O ID real da subscription Azure**, repetido dezenas de vezes em todo o projeto, substituído por um GUID placeholder.
- O IP interno real do servidor LDAP (`172.30.6.13`) e o hostname real do domain controller usado para registrar o DNS (`lincoln01.orizon.local`) genericizados.
- O domínio real da empresa (`orizon.local`, em formato de zona DNS e em formato de DN do LDAP — `DC=orizon,DC=local`) genericizado em todos os manifestos e playbooks.
- Um e-mail de distribuição real (`ld-equipe-devops@orizon.com.br`) usado como tag do resource group, genericizado.
- Os dois GUIDs de role definition do Azure (`Contributor`, `Network Contributor`) foram **mantidos como estão** — são IDs públicos e fixos do próprio Azure, iguais em qualquer tenant, não são segredos.
- `group_vars/all.yml`, inteiramente cifrado com Ansible Vault, foi removido do repositório. Copie `group_vars/all.example.yml`, preencha com os valores reais e criptografe com `ansible-vault encrypt` antes do uso.
