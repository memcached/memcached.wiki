## Contents

- [Proxy Middleware Machine](#proxy-middleware-machine)
    - [Middleware Architecture](#middleware-architecture)
    - [Middleware Pros](#middleware-pros)
    - [Middleware Cons](#middleware-cons)
- [Application Sidecar](#application-sidecar)
    - [Sidecar Architecture](#sidecar-architecture)
    - [Sidecar Pros](#sidecar-pros)
    - [Sidecar Cons](#sidecar-cons)
- [Cache Layering Proxy](#cache-layering-proxy)
    - [Cache Layering Architecture](#cache-layering-architecture)
    - [Cache Layering Pros](#cache-layering-pros)
    - [Cache Layering Cons](#cache-layering-cons)

<!-- end toc 3 -->

# Memcached Proxy Deployments

The memcached proxy is a flexible and lightweight system with few
dependencies. Any memcached binary can be a proxy, a cache server, or both.
This allows us to adjust easily based on application requirements.

---

## Proxy Middleware Machine

```mermaid
flowchart TD
    A[Application] -->|memcached protocol|B
    B{Memcached Proxy}
    B -->D[Memcached]
    B -->E[Memcached]
    B -->F[Memcached]
```

```mermaid
flowchart TD
    A[Application] -->|memcached protocol|B
    B{Memcached Proxy} -->foo1
    B -->bar1
subgraph foo1 [key prefix 'foo/']
    FN1[memcached]
    FN2[memcached]
    FN3[memcached]
end
subgraph bar1 [key prefix 'bar/']
    BN1[memcached]
    BN2[memcached]
    BN3[memcached]
end
```

### Middleware Architecture

### Middleware Pros

### Middleware Cons

---

## Application Sidecar

```mermaid
flowchart TD
subgraph app [Application Host]
  App[Application] -->|simplified memcached protocol| Prox{Memcached Proxy}
end
  Prox --> foo
subgraph foo [key prefix 'foo/']
  FN1[memcached]
  FN2[memcached]
  FN3[memcached]
end
  Prox --> bar
subgraph bar [key prefix 'bar/']
  BN1[memcached]
  BN2[memcached]
  BN3[memcached]
end
```

### Sidecar Architecture

### Sidecar Pros

### Sidecar Cons

---

## Cache Layering Proxy

```mermaid
flowchart TD
  App[Application] --> foo
subgraph foo [cache pool]
  C1[memcached]
  C2[memcached]
  C3[memcached]
end
foo --> rem
subgraph rem [remote pool]
  R1[memcached]
  R2[memcached]
  R3[memcached]
end
```

### Cache Layering Architecture

### Cache Layering Pros

### Cache Layering Cons

---

