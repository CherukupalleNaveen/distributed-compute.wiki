Server

Run DHT:
```
python -m petals.cli.run_dht --host_maddrs /ip4/0.0.0.0/tcp/31337 --identity_path bootstrap1.id
```

Run Main Node:
```
python -m petals.cli.run_server bigscience/bloomz-560m --initial_peers /ip4/65.108.151.120/tcp/31337/p
2p/QmbPdbE4bsjPGEV7KDepxPFBqmRtQuK479LVi8qvB8seL1 --torch_dtype float32 --num_blocks 24 --public_name VM-Peer
```

Health Monitor:
```
gunicorn app:app --bind 0.0.0.0:5000 --worker-class gthread --threads 10 --timeout 120
```

Chat Inference:
```
gunicorn app:app --bind 0.0.0.0:5050 --worker-class gthread --threads 100 --timeout 1000
```

See the panini.service status/start/stop/restart:
```
sudo systemctl {status/start/stop/restart} panini.service
```

See the panini.service logs:
```
sudo journalctl -u panini.service | tail -n 75
```


transformers version in pip - transformers==4.37.1