# Everium Gateway — Distribuição

Canal de distribuição do agente de streaming da Everium (mini PC da sala de velório).
Este repositório contém **apenas releases** — o código-fonte é privado.

## Instalação (Ubuntu 22.04+/24.04)

1. No painel Everium, menu **Gateways → Criar gateway** — copie a chave (aparece uma única vez).
2. No mini PC:

```bash
curl -fsSL https://github.com/VasTech-Development/everium-gateway-releases/releases/latest/download/install.sh \
  | sudo bash -s -- --key=CHAVE_DO_PAINEL
```

Flags opcionais: `--ws-url=URL` (ambiente), `--rtsp-cameras=rtsp://...` (câmeras IP), `--sim` (modo simulação).

## Upgrade

Rode o mesmo comando **sem** `--key` — a configuração existente é preservada.

## Verificar

```bash
systemctl status everium-gateway
journalctl -u everium-gateway -f
```

Suporte: Vastech.
