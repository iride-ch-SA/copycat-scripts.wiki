# Recipe: Acronis.Agent

```
cats install Acronis.Agent
```

Installs the Acronis Snap Deploy agent, used to capture and deploy images.

1. If `C:\Program Files\Acronis\SnapDeploy` already exists the recipe does nothing and exits `1`.
2. Otherwise it downloads `AcronisSnapDeployAgent64.msi` from the CopyCats storage bucket to
   `C:\Admin\Installers`.
3. Runs the MSI with `/quiet` — no interface, no questions.

64-bit only: the MSI is the x64 build and no 32-bit variant is handled.

Because the check is on the installation folder, reinstalling over an existing agent requires removing
it first.

Usually installed together with BgInfo through [`cats install Cats.Utils`](Recipe-Cats.Utils).
