The repository to be deployed can include submodules.

```yaml
|- .gitmodules
|- submodules
  |- module-a
    |- config/deploy.yml
    |- deploy
      |- production.yml
  |- module-b
    |- config/deploy.yml
    |- deploy
      |- production.yml
```