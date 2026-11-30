Axyl does not have garbage collection. This means that the user is required to manage the program's memory manually.

```
pack memory

use os

type AllocationError = enum {
    OutOfMemory,
    InvalidSize,
    InvalidAlignment,
    UnsupportedOperation
}

type AllocatorOperations = mask {
    Alloc,
    AllocZeroed,
    Realloc,
    Free,
    FreeAll
}

type Allocator = attribute {
    get query -> AllocatorOperations

    def alloc(size, alignment : iptr) -> Result<byte*, AllocationError>
    def alloc_zeroed(size, alignment : iptr) -> Result<byte*, AllocationError>
    def realloc(ptr : byte*, new_size, alignment : iptr) -> Result<byte*, AllocationError>
    def free(ptr : byte*) -> Maybe<AllocationError>
    def free_all() -> Maybe<AllocationError>
}

type LinearAllocator = struct : Allocator {
    private {
        data : byte*
        offset : iptr
        capacity : iptr
    }

    get query -> AllocatorOperations {
        return .Alloc | .AllocZeroed | .FreeAll
    }

    static def create(size : iptr) -> Arena {
        let buffer = os.reserve_virtual_memory(size)
        if buffer.failed {
            crash("Failed to reserve virtual memory for arena: " + err.message)
        }

        return Arena {
            data: data,
            offset; 0,
            capacity: size
        }
    }

    def alloc(size, alignment : iptr) -> Result<byte*, AllocationError> {
        let aligned_offset = (self.offset + alignment - 1) & ~(alignment - 1)
        if aligned_offset + size > self.capacity {
            return .fail(AllocationError.OutOfMemory)
        }

        let ptr = self.data + aligned_offset
        self.offset = aligned_offset + size
        return .succeed(ptr)
    }

    def alloc_zeroed(size, alignment : iptr) -> Result<byte*, AllocationError> {
        let result = self.alloc(size, alignment)
        if result.failed {
            return result
        }

        let ptr = result.value
        os.memset(ptr, 0, size)
        return .succeed(ptr)
    }

    def realloc(ptr : byte*, new_size, alignment : iptr) -> Result<byte*, AllocationError> {
        return .fail(AllocationError.UnsupportedOperation)
    }

    def free(ptr : byte*) -> Maybe<AllocationError> {
        return .fail(AllocationError.UnsupportedOperation)
    }

    def free_all() -> Maybe<AllocationError> {
        self.offset = 0
        return .succeed()
    }

    def destroy() {
        os.release_virtual_memory(self.data, self.capacity)
        data = null
        offset = 0
        capacity = 0
    }
}
```

```
def main(args: [string]) -> void {
    let arena = LinearAllocator.create(65536)

    let str = arena.alloc() as char*

    arena.destroy();
}
```
