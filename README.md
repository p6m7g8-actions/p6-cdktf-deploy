# p6m7g8-actions/p6-cdktf-deploy

- [p6m7g8-actions/p6-cdktf-deploy](#p6m7g8-actionsp6-cdktf-deploy)
  - [Usage](#usage)

## Usage

```yaml
      - name: CDK Build and Deploy
        uses: p6m7g8-actions/p6-cdktf-deploy@main
        with:
          aws_region: ${{ secrets.CDK_DEPLOY_REGION }}
          aws_role: ${{ secrets.AWS_ROLE }}
          aws_session_name: ${{ secrets.AWS_SESSION_NAME }}
          cdk_deploy_account: ${{ secrets.CDK_DEPLOY_ACCOUNT }}
          cdk_deploy_region: ${{ secrets.CDK_DEPLOY_REGION }}
```
