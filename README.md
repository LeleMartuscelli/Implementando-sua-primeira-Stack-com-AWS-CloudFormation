

<h1 align="center">🚀 Implementando sua Primeira Stack com AWS CloudFormation</h1>


<h2>🎯 Objetivos de Aprendizagem</h2>

<ul>
    <li>Compreender os conceitos fundamentais do AWS CloudFormation.</li>
    <li>Aplicar o modelo de Infraestrutura como Código (IaC).</li>
    <li>Criar stacks utilizando templates no formato YAML ou JSON.</li>
    <li>Documentar o processo de forma clara para reuso e estudo.</li>
</ul>

---

<h2>📌 1. O que é AWS CloudFormation?</h2>

<p>AWS CloudFormation é um serviço da AWS que permite criar, gerenciar e provisionar recursos de forma automatizada usando <strong>Infraestrutura como Código (IaC)</strong>. Isso significa que você descreve a infraestrutura desejada em um arquivo (template) e o CloudFormation cria, atualiza ou deleta tudo automaticamente para você.</p>

<h3>✅ Benefícios:</h3>
<ul>
    <li><strong>Automação e consistência:</strong> Garante que todos os ambientes sejam criados de maneira idêntica.</li>
    <li><strong>Redução de erros manuais:</strong> Minimizando falhas humanas no provisionamento.</li>
    <li><strong>Criação repetível de ambientes:</strong> Facilitando o trabalho com Dev, Teste e Produção.</li>
    <li><strong>Integração com DevOps e CI/CD.</strong></li>
    <li><strong>Controle de versões</strong> utilizando Git.</li>
</ul>

---

<h2>📄 2. Conceito de Template</h2>

<p>Um <strong>Template</strong> é um arquivo no formato <strong>YAML</strong> ou <strong>JSON</strong> que descreve todos os recursos que serão criados na AWS.</p>

<h3>🔧 Estrutura básica de um template:</h3>
<table>
    <thead>
        <tr>
            <th>Seção</th>
            <th>Função</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>AWSTemplateFormatVersion</code></td>
            <td>Define a versão do template (obrigatório).</td>
        </tr>
        <tr>
            <td><code>Description</code></td>
            <td>Explica o propósito do template.</td>
        </tr>
        <tr>
            <td><code>Parameters</code></td>
            <td>Valores dinâmicos de entrada, para reutilização.</td>
        </tr>
        <tr>
            <td><code>Mappings</code></td>
            <td>Tabelas estáticas reutilizáveis de busca (Ex: AMIs por Região).</td>
        </tr>
        <tr>
            <td><code>Resources</code></td>
            <td><strong>Onde os recursos da AWS são definidos (obrigatório).</strong></td>
        </tr>
        <tr>
            <td><code>Outputs</code></td>
            <td>Resultados exibidos após a criação da stack (Ex: URL de um Bucket).</td>
        </tr>
    </tbody>
</table>

<h3>📘 2.1 Exemplo de Template em YAML (Criação de Bucket S3)</h3>

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Exemplo de Stack CloudFormation para S3"
Parameters:
  NomeBucket:
    Type: String
    Description: Nome único do bucket S3
Resources:
  MeuBucketS3:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Ref NomeBucket
Outputs:
  NomeDoBucketCriado:
    Description: Nome do bucket gerado
    Value: !Ref MeuBucketS3
```

<h3>📗 2.2 Exemplo de Template em JSON (Criação de Instância EC2)</h3>

```json
{
  "AWSTemplateFormatVersion": "2010-09-09",
  "Description": "Exemplo de Stack CloudFormation para EC2",
  "Resources": {
    "MinhaInstanciaEC2": {
      "Type": "AWS::EC2::Instance",
      "Properties": {
        "InstanceType": "t2.micro",
        "ImageId": "ami-0c55b159cbfafe1f0"
      }
    }
  }
}
```

<h2>⚙️ 3. O que são Recursos (Resources)</h2>

<p>Os <strong>Resources</strong> são os componentes reais que serão criados na AWS a partir do template.</p>

<h3>Exemplos de Tipos de Recursos:</h3> <ul> <li><code>AWS::S3::Bucket</code> – Para armazenamento de arquivos.</li> <li><code>AWS::EC2::Instance</code> – Para máquinas virtuais.</li> <li><code>AWS::DynamoDB::Table</code> – Para tabelas NoSQL.</li> <li><code>AWS::Lambda::Function</code> – Para funções serverless.</li> <li><code>AWS::IAM::Role</code> – Para permissões e políticas de acesso.</li> </ul>

<h2>🧱 4. O que é uma Stack?</h2>

<p>Uma <strong>Stack</strong> é o conjunto de recursos criados a partir de um template. Ela representa a infraestrutura como um todo.</p>

<h3>🔄 Ciclo de vida de uma Stack:</h3> <table> <thead> <tr> <th>Etapa</th> <th>Descrição</th> </tr> </thead> <tbody> <tr> <td><code>Create Stack</code></td> <td>Criação inicial de todos os recursos definidos no template.</td> </tr> <tr> <td><code>Update Stack</code></td> <td>Atualização de recursos já existentes (CloudFormation cuida das dependências).</td> </tr> <tr> <td><code>Delete Stack</code></td> <td>Remoção automática e limpa de <strong>todos</strong> os recursos criados por aquela Stack.</td> </tr> </tbody> </table>

<h2>🎛️ 5. Parâmetros (Parameters)</h2>

<p>Permitem que o template seja <strong>reutilizável</strong>, adaptando valores conforme o ambiente (dev, prod, etc.) ou requisitos específicos.</p>


```yaml
Parameters:
  TipoInstanciaEC2:
    Type: String
    Default: t2.micro
    AllowedValues:
      - t2.micro
      - t3.micro
      - t3.small
    Description: Tipo da instância EC2 a ser provisionada.
```
<h2>🗺️ 6. Mapeamentos (Mappings)</h2>

<p>Armazenam valores fixos (como IDs de AMIs, URLs, etc.) que podem ser referenciados no template. Útil para diferenciar valores por região.</p>

```yaml
Mappings:
  Regioes:
    us-east-1:
      AMI: ami-123456
    us-west-2:
      AMI: ami-789012
Resources:
  EC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      # O !FindInMap busca o valor da AMI baseado na região atual
      ImageId: !FindInMap [Regioes, !Ref "AWS::Region", AMI]
```

<h2>📤 7. Outputs</h2>

<p>Usados para mostrar informações importantes (como endpoints, URLs, nomes de recursos) após a criação ou atualização bem-sucedida da Stack. Podem ser consumidos por outras Stacks.</p>

```yaml
Outputs:
  URLBucket:
    Description: URL do Bucket S3 criado.
    Value: !Sub "[https://s3.amazonaws.com/$](https://s3.amazonaws.com/$){MeuBucketS3}"
```

<h2>🛠️ 8. Boas Práticas</h2>

<ul> <li>Utilize <strong>YAML</strong> pela simplicidade e legibilidade.</li> <li>Organize parâmetros e recursos claramente.</li> <li>Use <strong>controle de versão</strong> com Git para seus templates.</li> <li>Sempre utilize recursos com nomes descritivos.</li> <li>Teste templates no <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/working-with-templates-cfn-designer.html" target="_blank">AWS CloudFormation Designer</a>.</li> </ul>

<h2>🧭 9. Fluxo de Funcionamento</h2>

<pre> [ Usuário ] ↓ envia template (YAML/JSON) [ AWS CloudFormation ] ↓ interpreta e resolve dependências [ Provisão dos Recursos (S3, EC2, Lambda, etc.) ] ↓ [ Stack criada com sucesso / Outputs exibidos ] </pre>

<h2>📎 10. Benefícios do AWS CloudFormation</h2>

<p>O CloudFormation é a base para a gestão moderna de infraestrutura na AWS:</p> <ul> <li><strong>Automação completa</strong> da infraestrutura.</li> <li><strong>Reprodutibilidade e padronização</strong> de ambientes.</li> <li><strong>Redução de custos e erros</strong> por automação.</li> <li>Facilidade para <strong>replicar ambientes</strong> em diferentes regiões.</li> <li><strong>Integração nativa</strong> com DevOps e CI/CD.</li> </ul>

<h2>✅ Conclusão</h2>

<p>O AWS CloudFormation é uma ferramenta essencial para qualquer pessoa que deseja construir e gerenciar infraestrutura na nuvem de forma profissional, automatizada e escalável. Começar com CloudFormation é o primeiro passo para o mundo de IaC!</p>

<h2>📚 Recursos Úteis</h2>

<ul> <li><strong>Documentação oficial:</strong> <a href="https://docs.aws.amazon.com/cloudformation" target="_blank">https://docs.aws.amazon.com/cloudformation</a></li> <li><strong>Exemplos práticos da AWS:</strong> <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/sample-templates.html" target="_blank">https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/sample-templates.html</a></li> </ul>


