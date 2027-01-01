## Pandoc Presentation Creator - Release ${CI_COMMIT_TAG}

### Docker Images

- **Beamer:** `${CI_REGISTRY_IMAGE}/beamer-full:${TAG_NO_V}`
- **Beamer (latest):** `${CI_REGISTRY_IMAGE}/beamer-full:latest`

### Usage

Pull and run the Beamer image:

```bash
docker pull ${CI_REGISTRY_IMAGE}/beamer-full:${TAG_NO_V}

docker run --rm -v $(pwd):/data --user root \
  ${CI_REGISTRY_IMAGE}/beamer-full:${TAG_NO_V} \
  --defaults /opt/pandoc/defaults/beamer.yaml \
  /data/slides/your-presentation.md \
  -o /data/output/presentation.pdf
```

### Test Artifacts

See the attached PDF files generated during CI testing.
