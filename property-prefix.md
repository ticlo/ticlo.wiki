## `>abc` : input

input change will notify the logic

##### `>>abc` system input, has effect before the logic is ready 
  * `>>type` logic type of the block
  * `>>` direct run, cause the block to run at once
  * `>>trigger` put block in the queue and run it later
  * `>>mode` mode of how block works, mode can be 
     * auto : input change always trigger logic
     * delayed : same as auto, but can't be triggered right after block is created
     * manual : only trigger change can trigger block, other input change are ignored
     * disabled : input change will never trigger block, (direct run still works)

## `<abc` : output

output are not serializable and only used for logic output

##### `<<abc` system output, not controlled by logic code 
  * `<<` on finish, output the finish event or error

## `@abc` : attribute

attributes are property that's not used by logic, it's used for things like UI layout, modified date, or user defined metadata

## other : child block

child block can only have block value or null<br>
number, string, bool, map or array can't be set to block property

##### `+abc` extension blocks that won't be re-captured by repeater