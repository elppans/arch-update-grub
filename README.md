# arch-update-grub

Para regenerar o `grub.cfg` no Arch Linux (e, se solicitado, reinstalar/atualizar o binário/bootloader conforme o modo de inicialização detectado), o script verifica o modo de firmware (`UEFI` via `/sys/firmware/efi/efivars` ou `BIOS/Legacy` via ausência de EFI e detecção de disco/partição de boot), valida permissões de root e executa `grub-mkconfig`.

- Script:
```bash
/usr/local/bin/update-grub
```

---

### Instalação e Uso

1. Salvar o script em `/usr/local/bin/update-grub` e dar permissão de execução
```bash
sudo chmod +x /usr/local/bin/update-grub
```
2. Atualizar apenas `/boot/grub/grub.cfg` (uso padrão)
```bash
sudo update-grub
```

3. Reinstalar o bootloader no firmware detectado + atualizar `/boot/grub/grub.cfg`
```bash
sudo update-grub --reinstall-boot
```

---

### Detalhes de Funcionamento e Limites

| Cenário | Comportamento do Script | Observações Técnicas |
| --- | --- | --- |
| **UEFI** | Detecta `/sys/firmware/efi` ou `efivars`, mapeia `uname -m` (`x86_64-efi`, `arm64-efi`, etc.) e localiza o mountpoint `vfat`/`fat32` (`/efi`, `/boot/efi`, `/boot`). | Em sistemas com **Secure Boot** ativo, a reinstalação com `grub-install` pode exigir assinatura via `sbctl` ou uso do binário assinado da distribuição. |
| **BIOS / Legacy** | Sem diretório EFI, infere o disco pai (`PKNAME` / `TYPE=disk`) a partir de `/boot` ou `/`. | Em sistemas multi-disco ou com RAID/LVM/LUKS complexos, valide o disco alvo antes de usar `--reinstall-boot`. |
| **Outros sistemas operacionais** | Delega ao `grub-mkconfig`; se `os-prober` estiver instalado e habilitado em `/etc/default/grub` (`GRUB_DISABLE_OS_PROBER=false`), outras entradas serão incluídas. | O Arch Linux mantém `GRUB_DISABLE_OS_PROBER=true` por padrão. |
| **Chroot** | Se rodar dentro de um `chroot` sem `/sys/firmware/efi` montado, a detecção pode cair em `BIOS` mesmo em placa UEFI. | Monte `efivarfs` no `chroot` se precisar forçar/detectar `UEFI` com precisão. |
