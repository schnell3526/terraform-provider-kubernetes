# Unofficial network mirror for hashicorp/kubernetes (fork builds)

Serves `hashicorp/kubernetes` 3.6.0-fork.1 (upstream v3.6.0 + hashicorp/terraform-provider-kubernetes#3068). Unsigned; stopgap until the fix is released upstream. Zips live in this repo's GitHub Releases.

```hcl
provider_installation {
  network_mirror {
    url     = "https://schnell3526.github.io/terraform-provider-kubernetes/"
    include = ["registry.terraform.io/hashicorp/kubernetes"]
  }
  direct {
    exclude = ["registry.terraform.io/hashicorp/kubernetes"]
  }
}
```
