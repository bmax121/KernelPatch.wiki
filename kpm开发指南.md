kpm是通过内核加载elf，执行修改进行hook的一种模块
# kpm中有哪里函数可供执行
在KernelPatch中函数有进行KP_EXPORT_SYMBOL导出的符号都可以在kpm中直接执行。  
你可以使用常用的hook_syscalln,unhook_syscalln进行systemcall的hook拦截或者使用hook_wrap对函数进行拦截。  
# 我该如何调用或hook查看内核已有的函数  
你可以使用kptools -i kernel -d 导出目前内核所有的函数，并使用工具查找到的kallsyms_lookup_name找到函数的位置，并执行hook或者调用  
# hook的参数调用是什么以及需要注意什么  
对于系统调用的hook
hook_err_t rc = hook_syscalln(__NR_supercall, 3, supercall_before, 0, userdata);
四个参数分别为系统号，调用参数个数，函数执行前执行，函数执行后执行，以及用户数据，对于用户数据，如果是字符数据使用compat_copy_to_user和compat_strncpy_from_user进行数据传递。befor和after可以任一为0即可不执行。
在hook时我们**不会**暂停cpu，如果你需要对部分地址进行字节的修改并且不是一次性修改，请手动暂停cpu。
static void before_skip_function(hook_fargs8_t *args, void *udata)
{
    args->skip_origin = 1;
    return;
}
如果你想在befor之前告知不需要执行原函数，使用args->skip_origin = 1;来跳过原函数的执行，
我们提供了args->local.data0-9来暂存hook时的数据，以便hook执行前后数据的互通。
# pull request须知
请不要针对某一个特殊机型来修复，除非这个机型有非常明显的特征。
请不要提交内存读写相关的，这部分应该由kpm进行操作。
如果提交的是辅助函数应该尽量精简易用


