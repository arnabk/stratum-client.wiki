Welcome to the stratum-client wiki!

# TODO

## Integration tests
- Test for onError getting called
- Test if autoconnect works
- Test if onAthorize getting called
- Test if onAuthorize getting called when not specified
- Test onSubmitWork getting called

## Unit tests
- onConnect
- onClose
- onAuthorize
- onNewDifficulty
- onSubscribe
- onNewMiningWork
- onSubmitWork

## Misc
- Update package.json for `test` script
- Travis-ci integration to run int-test
- Istanbul for code coverage
- submitWork()
- Update validation to make sure that onNewMiningWork is only allowed when worker is specified. Write tests for this function