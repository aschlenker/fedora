# Contributing

## Format

```bash
npx prettier --write .
shfmt -l -w include
shfmt -l -w scripts
```

## Check

```bash
shellcheck -x -s bash -o all include/*
shellcheck -x -s bash -o all scripts/*
```
