> [Wiki](Home) ▸ **API Reference**

### x

- [Inputs](Values#inputs) - Values provided to begin statements
- [Outputs](Values#outputs) - Values provided to begin statements

### x

- [begin.Promise](Promise) [begin.promise()](Promise#begin-promise) - Creates a promise

#### Statements

- [catch()](Catch) - catch errors in a block
- [finally()](Finally) - finally
- [then()](Then) - executes one step
- [wait()](Wait) - waits for a time
- [while()](While), [until()](While#unless) - loop while or until a condition is met
- [each()](Each) - iterate through an array, an object or a specific number of times
- [stream()](Stream) - iterate over a stream until close
- [retry()](Retry) - retry a block until success
- [if()](If) - conditional 
- [case()](Case) - catch errors in a block
- [begin()..end()](Block) - catch errors in a block
- [get()](GetSet#get), [set()](GetSet#set) - catch errors in a block

### Plugins

In addition to the built-in types of statements, begin may be extended to support additional statements. 

- [begin.plugin](Plugin) - Adding additional statements

### Hooks

Begin's behavior may be extended

- [begin.Hook](Hook) - catch errors in a block




