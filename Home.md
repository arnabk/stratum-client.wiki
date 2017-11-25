# NodeJS stratum client
A NodeJS based stratum client for communication with stratum pool

## Installation

    $ npm i stratum-client --save

## Usage

    const client = require('stratum-client');
    const handle = client({
      server: "stratum.slushpool.com",
      port: 3333,
      worker: "arnabk.1",
      autoReconnectOnError: true,
      onConnect: () => console.log('Connected to server'),
      onClose: () => console.log('Connection closed'),
      onError: (error) => console.log('Error', error.message),
      onAuthorize: () => console.log('Worker authorized'),
      onNewDifficulty: (newDiff) => console.log('New difficulty', newDiff),
      onSubscribe: (subscribeData) => console.log('[Subscribe]', subscribeData),
      onNewMiningWork: (newWork) => console.log('[New Work]', newWork),
    });

_server_ — stratum server to connect, **required**

_port_ — port of the stratum server, **required**

_worker_ — worker that should be authorized to do the mining, **required**

_autoReconnectOnError_ — Whether to reconnect on connection drops

_onConnect_ — Called when connection to server is successfully established

_onClose_ — Called when connection to server is closed/terminated

_onError_ — Any error reported by server

_onAuthorize_ — Called when the worker is authorized. The first parameter is error and the second is result. The first 

_parameter_ is null when authorization is successful

_onNewDifficulty_ — Called when difficulty is changed

_onSubscribe_ — Called when mining notification subscription is successful

_onNewMiningWork_ — Called when a new mining work is available for the worker authorized above

## Shutting down

    handle.shutdown();