1. 统计文件个数
find . -name "*.java" |wc -l
2. 统计文件行数
find . -name "*.java" |xargs cat|wc -l
3. 统计文件行数并过滤空行
find . -name "*.java" |xargs cat|grep -v ^$|wc -l
4. 统计文件个数并计算每个文件的行数
find ./ -iname "*.java"|xargs wc -l

InterfaceCount.py
```
import os
import com.cc.python.interfacecount.check_project_list as project_list
from com.cc.python.interfacecount.CollectEtsTest import get_content_list, get_history_method_test_map
from com.cc.python.interfacecount.CommonApi import get_classes_by_line, all_not_include_set, print_method_details, \
    is_construction, TYPE_CLASSES_CLASS_DEF, TYPE_CLASSES_ENUM_DEF, TYPE_CLASSES_METHOD_DEF, code_root

history_method_and_test = code_root + "interface_count_result-history.txt"
history_method_and_test_map = {}


def deal_one_file(__file_path):
    my_file = open(__file_path, encoding='UTF-8')
    list_of_all_the_lines = my_file.readlines()
    hide_for_class = False
    has_got_class = False
    systemapi_count = 0
    current_class_name = ""
    line_temp = ""
    for line in list_of_all_the_lines:
        # 暂时不考虑不带public的情况，后续优化
        if line_temp != "":
            line_temp += (" " + line.strip())
            if line_temp.find(')') != -1:
                line = line_temp
                line_temp = ""
            else:
                continue
        if "@hide" in line:
            if has_got_class and ~hide_for_class:
                pass
                # print("hide标签出现在class文件之后，请手动检查此类" + __file_path)
            else:
                hide_for_class = True
                # print("此类为hide类" + __file_path)
            continue
        if "@SystemApi" in line:
            systemapi_count = systemapi_count + 1
            continue
        if "public" not in line and "protected" not in line:
            continue
        if "@param" in line:
            continue
        # 去掉前后多余空格和换行符
        line = line.strip()

        # 过滤注释
        if line.startswith("//"):
            continue
        if line.startswith("*"):
            continue
        if line.startswith("/*"):
            continue

        # 按照空格进行划分
        line_split = line.split(" ")
        # 长度低于3的我们不管，一般是变量名
        # if len(line_split) <= 3:
        #    continue
        # 类别划分：变量定义、类定义、接口定义
        classes = get_classes_by_line(line)
        is_system_api = False
        if classes == TYPE_CLASSES_CLASS_DEF:  # 类定义
            try:
                base_count = 2
                if "final" in line:
                    base_count = base_count + 1
                if "abstract" in line:
                    base_count = base_count + 1
                current_class_name = line.split(' ')[base_count]
                has_got_class = True
            except IndexError as ie:
                print(line_split)
                print(ie)
        elif classes == TYPE_CLASSES_ENUM_DEF:  # 枚举定义
            pass
        elif systemapi_count > 0:
            is_system_api = True
            systemapi_count = systemapi_count - 1
        else:
            systemapi_count = systemapi_count - 1
        # 获取接口名
        if classes == TYPE_CLASSES_METHOD_DEF:  # 接口定义
            # 判断左右括号是否匹配
            if line.find('(') == -1:
                print("Error, No left brackets" + line)
            else:
                if line.find(')') == -1:
                    line_temp += line
                    continue
            if is_construction(current_class_name, line):
                print("is_construction, continue!")
                continue
        # 打印信息
        try:
            print_method_details(line, __file_path, classes, hide_for_class, is_system_api, f, test_list,
                                 history_method_and_test_map)
        except IndexError as ie:
            continue
    # if systemapi_count > 0:
    #     print("有富余的SystemAPI标签，请检查" + __file_path + ", count = " + str(systemapi_count))
    # elif systemapi_count < 0:
    #     print("缺少SystemAPI标签，请检查" + __file_path + ", count = " + str(systemapi_count))


def deal_one_folder(__root_dir):
    for __root, __dirs, __files in os.walk(__root_dir):
        # 遍历某目录下的所有文件夹与文件的路径、输出中文乱码问题
        # 参考文章：http://blog.csdn.net/yongh701/article/details/46907383
        if '.git' in __root:
            continue
        # print(__root, __dirs, __files)
        for __file in __files:
            __file_path = os.path.join(__root, __file)
            deal_one_file(__file_path)


if __name__ == '__main__':
    f = open(code_root + "interface_count_result.txt", "w+", encoding='UTF-8')
    test_list = get_content_list()
    history_method_and_test_map = get_history_method_test_map(history_method_and_test)
    print("类名" + "\t"
          + "所属部件" + "\t"
          + "类Or变量Or接口" + "\t"
          + "接口类型(F/E/部件/封装)" + "\t"
          + "定义" + "\t"
          + "是否是hide" + "\t"
          + "是否是SystemAPI" + "\t"
          + "接口名称" + "\t"
          + "接口参数" + "\t"
          + "接口返回值" + "\t"
          + "类名+接口名+参数+返回值" + "\t"
          + "错误提示" + "\t"
          + "是否关联了ETS" + "\t"
          + "关联用例数量" + "\t"
          + "ETS关联的路径及函数\t", file=f)
    for file_or_path in project_list.check_project_list:
        full_file_path = code_root + file_or_path
        print("full_file_path, %s" % full_file_path)
        if os.path.isdir(full_file_path):
            deal_one_folder(full_file_path)
        elif os.path.isfile(full_file_path):
            deal_one_file(full_file_path)
        else:
            print("error: %s" % full_file_path)
    f.close()
    print(all_not_include_set)
```

GT:
```
import os
import platform
import re
import com.cc.python.interfacecount.check_project_list as project_list
from com.cc.python.interfacecount.CommonApi import get_method_name_and_args, get_return_class_and_static_method, \
    TYPE_CLASSES_CLASS_DEF, TYPE_CLASSES_METHOD_DEF, is_construction, get_classes_by_line, code_root

# HISTORY:
# 2019/4/25
# 1. 去掉异常保护；
# 2. 微调格式符合编码规范；主要是空行；
# 3. 将参数名称由FAKE_XXXYYY的形式变为FAKE_XXX_YYY；
# 2019/4/26
# 1. FAKE_XXX_YYY自动生成到代码里
# 2. 调整import的顺序及内容
# 2019/4/27
# 1. 新增自动import测试类包的功能
# 2. 新增assertNotNull(mXXX); 保证每一个用例都至少由一个断言
# 3. 不再手工三选一初始化测试对象，而是通过能否找到单例函数自动选择，找不到则采用直接new的形式

# key: 文件名; value: 自动生成的测试代码
test_file_map = {}
# key: 文件名; value: 测试函数类名列表（防止重复生成）
test_method_map = {}
# key: 文件名; value: 包名
test_import_map = {}
# key: 文件名; value: 单例名字，如果为None，用new的方式创建
test_instance_name_map = {}
# FAKE_XXX_YYY列表
test_fake_para_list = {}
# AR/DTS
JIRA_NUMBER = 'AR000C3P29'  # AR000C3P27
# 功能点编号
FUNCTION_NUMBER = 'TELE006001'
# 测试函数级别
TEST_LEVEL = 3


def deal_one_file(__file_path):
    my_file = open(__file_path, encoding='UTF-8')
    current_class_name = ""
    line_temp = ""
    is_first_method = True
    package_name = ""
    for line in my_file:
        # 暂时不考虑不带public的情况，后续优化
        if line_temp != "":
            line_temp += (" " + line.strip())
            if line_temp.find(')') != -1:
                line = line_temp
                line_temp = ""
            else:
                continue
        if "package" in line:
            package_name = line[8: len(line) - 2]
            continue
        if "public" not in line and "protected" not in line:
            continue
        if "@param" in line:
            continue
        # 去掉前后多余空格和换行符
        line = line.strip()

        # 过滤注释
        if line.startswith("//"):
            continue
        if line.startswith("*"):
            continue
        if line.startswith("/*"):
            continue

        # 先判断是不是类定义
        classes = get_classes_by_line(line)
        if classes == TYPE_CLASSES_CLASS_DEF:
            base_count = 2
            if "final" in line:
                base_count = base_count + 1
            if "abstract" in line:
                base_count = base_count + 1
            current_class_name = line.split(' ')[base_count]
            package_name += '.' + current_class_name
            # print(line)
            print("current pkg: %s, current_class: %s" % (package_name, current_class_name))
            test_import_map[current_class_name] = package_name
            continue
        # 不是接口定义的忽略他们
        if classes != TYPE_CLASSES_METHOD_DEF:
            continue
        # 判断左右括号是否匹配
        if line.find('(') == -1:
            print("Error, No left brackets")
        else:
            if line.find(')') == -1:
                line_temp += line
                continue
        if is_construction(current_class_name, line):
            print("is_construction, continue!")
            continue
        # 获取返回值类型
        return_class, is_static_method = get_return_class_and_static_method(line)
        # 获取函数名称及参数列表
        method_name, args = get_method_name_and_args(line)
        # 判断是否是单例
        is_single_instance = is_single_instance_method(return_class, current_class_name)
        # print(current_class_name, is_single_instance, method_name)
        # 如果是单例，记住单例的名字
        if is_single_instance:
            single_instance_name = method_name
            if not test_instance_name_map.__contains__(current_class_name):
                test_instance_name_map[current_class_name] = single_instance_name

        # 测试类的名字
        test_part = get_test_part_by_method_name(is_first_method, method_name, current_class_name, return_class,
                                                 is_static_method, args)
        is_first_method = False
        # print(test_part)


def is_single_instance_method(return_class, current_class_name):
    # print(return_class, current_class_name)
    is_single_instance = False
    if return_class == current_class_name:
        # print("It is single instance method")
        is_single_instance = True
    return is_single_instance


def get_test_part_by_method_name(is_first_method, method_name, current_class_name, return_class, is_static_method,
                                 args):
    method_list = test_method_map.get(current_class_name)
    if not method_list:
        method_list = []
    test_method_name = 'test_%s_default' % method_name
    count = 1
    while test_method_name in method_list:
        # print('%s in list: ' % test_method_name)
        test_method_name = 'test_%s_default%d' % (method_name, count)
        count = count + 1
    method_list.append(test_method_name)
    test_method_map[current_class_name] = method_list

    # test_part_1 测试函数注释及测试函数定义
    if is_first_method:
        test_part_1 = "\n"
    else:
        test_part_1 = "\n\n"
    test_part_1 += '    /**\n'
    test_part_1 += '     * @tc.req desc = "%s接口测试" jira = "%s"\n' % (method_name, JIRA_NUMBER)
    test_part_1 += '     * @tc.test desc = "test for %s.java interfaces: %s"\n' % (current_class_name, method_name)
    test_part_1 += '     * no = "%s" name = "%s" level = "%d"\n' % (FUNCTION_NUMBER, test_method_name, TEST_LEVEL)
    test_part_1 += '     * @tc.steps desc = "调用接口%s"\n' % method_name
    test_part_1 += '     * @tc.spec input = "调用接口%s"\n' % method_name
    test_part_1 += '     * output = "接口存在，调用正常"\n'
    test_part_1 += '     */\n'
    test_part_1 += '    @Test\n'
    test_part_1 += '    @Level%d\n' % TEST_LEVEL
    test_part_1 += '    public void %s() {\n' % test_method_name

    # 初始化8个空格，用于缩进
    # 用try catch的方式，看是否能捕获到异常
    # test_part_2 入参定义
    test_part_2 = ''
    test_part_2 += '        assertNotNull(m%s);\n' % current_class_name
    # test_part_3 函数调用
    test_part_3 = ''
    # test_part_4 断言检查
    test_part_4 = ''
    # 看是否有返回值
    if return_class == "void":
        test_part_3 += '        '
        has_return_class = False
    else:
        test_part_3 += '        %s result = ' % return_class
        has_return_class = True
    # 根据是否是static方法，看是用类的成员变量调用，还是用类直接调用
    if is_static_method:
        caller_name = current_class_name
    else:
        caller_name = 'm%s' % current_class_name
    # 如果args为None，代表是无参的函数
    if args:
        # 尖括号匹配
        try:
            left_angle_brackets_index = args.index('<')
            right_angle_brackets_index = args.index('>')
            if left_angle_brackets_index != -1 and right_angle_brackets_index != -1:
                angle_bracket_content = args[left_angle_brackets_index + 1: right_angle_brackets_index]
                print(angle_bracket_content)
                comma_index = angle_bracket_content.index(',')
                print("before:" + args)
                if comma_index != -1:
                    args = args[0: left_angle_brackets_index + 1 + comma_index] + "|" + \
                           args[left_angle_brackets_index + 2 + comma_index:]
                print("after:" + args)
        except Exception:
            pass
        args_split = args.split(',')
        args_value_list = ''
        # print(args_split)
        # 参数列表
        for one_arg in args_split:
            one_arg = one_arg.strip()
            one_arg_split = one_arg.split(' ')
            # print(one_arg)
            args_type = one_arg_split[0]
            args_name = one_arg_split[1]
            args_fake_content = get_fake_content(args_type, args_name)
            arg_list = test_fake_para_list.get(current_class_name)
            if not arg_list:
                arg_list = []
            arg_list.append(args_fake_content + ',' + args_type)
            # print(args_name + ',' + args_type + ',' + args_fake_content)
            test_fake_para_list[current_class_name] = arg_list
            test_part_2 += '        %s = %s;\n' % (one_arg, args_fake_content)
            args_value_list += args_name + ', '
        args_value_list = args_value_list[0: len(args_value_list) - 2]
        test_part_4 += '%s.%s(%s);\n' % (caller_name, method_name, args_value_list)
    else:
        test_part_4 += '%s.%s();\n' % (caller_name, method_name)
    if has_return_class:
        test_part_4 += '        assertNotNull(result);\n'
    test_part_4 += '    }'

    test_str = test_file_map.get(current_class_name)
    if not test_str:
        test_str = ""
    test_str += test_part_1 + test_part_2 + test_part_3 + test_part_4
    test_file_map[current_class_name] = test_str
    return test_str


def get_fake_content(args_type, args_name):
    res = re.match(r'((?P<first>[a-z]+)(?P<second>[A-Z]*))+', args_name)
    result = ''
    if res:
        for one_char in args_name:
            if one_char.islower():
                result += one_char.upper()
            else:
                result += '_' + one_char
    else:
        result = args_name.upper()
    return 'FAKE_' + result


def deal_one_folder(__root_dir):
    for __root, __dirs, __files in os.walk(__root_dir):
        # 遍历某目录下的所有文件夹与文件的路径、输出中文乱码问题
        # 参考文章：http://blog.csdn.net/yongh701/article/details/46907383
        if '.git' in __root:
            continue
        print(__root, __dirs, __files)
        for __file in __files:
            __file_path = os.path.join(__root, __file)
            deal_one_file(__file_path)


def get_arg_content_by_type(arg_type):
    if arg_type == "int":
        return '-1'
    elif arg_type == 'boolean':
        return 'false'
    elif arg_type == 'long':
        return '0L'
    else:
        return 'null'


def run():
    print('platform.system() = ' + platform.system())
    if platform.system() == 'Windows':
        code_path = code_root
        # 如果报No such file or directory，需要手动创建test_gen目录
        output_path = code_path + 'test_gen\\'
    else:
        # Mac: 'Darwin'
        code_path = '/Users/clevercong/AndroidStudioProjects/TestApplication/'
        output_path = code_path + 'app/src/test/java/com/huawei/part/telephony/ftest/'

    # 遍历所有目录的所有文件，收集所有public的接口
    for file_or_path in project_list.check_project_list:
        full_file_path = code_path + file_or_path
        if os.path.isdir(full_file_path):
            deal_one_folder(full_file_path)
        elif os.path.isfile(full_file_path):
            deal_one_file(full_file_path)
        else:
            print("error: %s" % full_file_path)

    # 自动生成Test文件
    if not GenerateTest:
        return
    for key, value in test_file_map.items():
        # 自动生成参数列表
        args_list = ""
        arg_list_from_map = test_fake_para_list.get(key)
        if arg_list_from_map:
            for arg_name_and_type in test_fake_para_list.get(key):
                arg_name_and_type_array = arg_name_and_type.split(',')
                arg_name = arg_name_and_type_array[0]
                arg_type = arg_name_and_type_array[1]
                arg_content = get_arg_content_by_type(arg_type)
                args_list += '\n\n    private static final %s %s = %s;' % (arg_type, arg_name, arg_content)

        # 自动生成初始化类的代码
        init_method = ""
        if test_instance_name_map.__contains__(key):
            instance_name = test_instance_name_map[key]
            init_method += "m%s = %s.%s();" % (key, key, instance_name)
        else:
            init_method += "m%s = new %s();" % (key, key)

        # 如果报No such file or directory，需要手动创建test_gen目录
        f = open(output_path + 'Test' + key + ".java", "w+", encoding='utf-8')
        file_title = ''
        import_class = test_import_map[key]
        file_title += '''/*
 * Copyright (c) Huawei Technologies Co., Ltd. 2019-2019. All rights reserved.
 */

package com.huawei.part.telephony.partinterfacetest;

import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;

import %s;
import com.android.internal.telephony.BaseTelephonyTest;
import com.huawei.ets.Level3;
import com.huawei.ets.runner.ETSRunner;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertTrue;
import static org.junit.Assert.assertNotNull;
import static org.junit.Assert.assertNull;

/**
 * @author lichunlin 00352823
 * @tc.req desc = "%s.java for F interface test in hwsystemsdk"  jira = "%s"
 * @since 2019-06-11
 */
@RunWith(ETSRunner.class)
public class %s extends BaseTelephonyTest {
    private static final String TAG = "%s";

    private %s m%s;%s

    /**
     * 用例开始执行之前，进行一些初始化操作
     */
    @Before
    public void setUp() {
        super.setUp(TAG);
        %s
    }

    /**
     * 用例开始执行结束后，进行一些恢复操作
     */
    @After
    @Override
    public void tearDown() {
        super.tearDown();
        m%s = null;
    }''' % (import_class, key, JIRA_NUMBER, 'Test' + key, 'Test' + key, key, key, args_list, init_method, key)
        print(file_title, file=f)
        print(value, file=f)
        print('}', file=f)
        f.close()


if __name__ == '__main__':
    GenerateTest = True
    # f = open(code_root + "interface_count_result.txt", "w+")
    # print("类名" + "\t" + "类Or变量Or接口" + "\t" + "定义" + "\t" + "是否是hide类\t是否是SystemAPI\t" + "（接口）名称" + "\t" + "接口参数" + "\t"
    #       + "返回值" + "\t" + "类名+接口名+参数+返回值" + "\t" + "错误提示" + "\t", file=f)
    run()
```

CommonApi
```
import os

import com.cc.python.interfacecount.check_project_list as project_list

# 配置区
# 代码根目录
code_root = 'O:\\version\\10.0\\'
# code_root = 'P:\\10.0\\'
# 是否统计ETS信息
GET_ETS_INFO = True
# 最大ETS用例数目
ETS_NO_MAX = 5
# 是否精确匹配ETS
EXACT_MATCH = False

TYPE_CLASSES_CLASS_DEF = "类定义"
TYPE_CLASSES_ENUM_DEF = "枚举定义"
TYPE_CLASSES_CONSTANTS_DEF = "常量定义"
TYPE_CLASSES_VARIABLE_DEF = "变量定义"
TYPE_CLASSES_METHOD_DEF = "接口定义"

all_not_include_set = set()


# 根据= class判断是变量定义、类定义、接口定义
def get_classes_by_line(_line):
    if "class" in _line:
        return TYPE_CLASSES_CLASS_DEF
    elif "enum" in _line:
        return TYPE_CLASSES_ENUM_DEF
    elif "interface" in _line:
        return TYPE_CLASSES_CLASS_DEF
    elif "=" in _line:
        if "final" in _line:
            return TYPE_CLASSES_CONSTANTS_DEF
        else:
            return TYPE_CLASSES_VARIABLE_DEF
    elif ";" in _line and "(" not in _line:
        return TYPE_CLASSES_VARIABLE_DEF
    else:
        if "(" in _line:
            return TYPE_CLASSES_METHOD_DEF
        else:
            return TYPE_CLASSES_CONSTANTS_DEF


# 获取函数名
# 这个传参进来的话，要去除括号哦，建议使用get_method_name_and_args代替此函数
def get_method_name(current_line_minus_brackets):
    method_name_location = 2
    if "static" in current_line_minus_brackets:
        method_name_location = method_name_location + 1
    if "synchronized" in current_line_minus_brackets:
        method_name_location = method_name_location + 1
    if "native" in current_line_minus_brackets:
        method_name_location = method_name_location + 1
    # print("get_method_name: %s" % method_name)
    method_name = current_line_minus_brackets.split(' ')[method_name_location]
    return method_name


# 获取函数名和参数列表
def get_method_name_and_args(current_line):
    # print(current_line)
    left_brackets_location = current_line.index('(')
    right_brackets_location = current_line.index(')')
    # print(left_brackets_location, right_brackets_location)
    # 左右括号的距离为1，代表是无参数
    if right_brackets_location - left_brackets_location == 1:
        args = None
    else:
        args = current_line[left_brackets_location + 1: right_brackets_location]
    line_minus_brackets = current_line[0: left_brackets_location]
    method_name = get_method_name(line_minus_brackets)
    # print(method_name, args)
    return method_name, args


# 获取返回值和是否为静态函数
def get_return_class_and_static_method(current_line):
    if "static" in current_line:
        if "synchronized" in current_line:
            return_class = current_line.split(' ')[3]
        else:
            return_class = current_line.split(' ')[2]
        is_static_method = True
    else:
        return_class = current_line.split(' ')[1]
        is_static_method = False
    # print("return class: %s" % return_class)
    return return_class, is_static_method


# 根据()寻找参数列表
def get_param_by_line(_name, _line):
    error_msg = ""
    # 1. 返回值检查
    return_type, is_static_method = get_return_class_and_static_method(_line)

    # 1.1 黑白名单检查
    if _name in project_list.white_function_list:
        return "Can not got it", return_type, "老铁没毛病（白名单）"
    if _name in project_list.black_function_list:
        return "Can not got it", return_type, "老铁有毛病（黑名单）"

    if return_type not in project_list.base_data_type_list:
        error_msg += "返回值类型非基本类型，请整改"

    # 2. 参数检查
    before_index = _line.find('(') + 1
    after_index = _line.find(')')

    if before_index != -1 and after_index != -1:
        param = _line[before_index:after_index]
    else:
        param = "Can not got it"
        error_msg += "大括号不齐全，请检查"
        return param, return_type, error_msg

    # 3. 无参情况特殊处理
    param = param.strip()
    if len(param) == 0:
        if len(error_msg) == 0:
            error_msg = "老铁没毛病"
        return "No Param", return_type, error_msg

    # 4. 参数类型检查
    params = param.split(",")
    for param_type_value in params:
        param_type_value = param_type_value.strip()
        param_type_values = param_type_value.split(" ")
        if len(param_type_values) < 2:
            error_msg += "参数数量不对，请检查"
            return param, return_type, error_msg
        param_type = param_type_values[0]
        if param_type not in project_list.base_data_type_list:
            error_msg += "参数类型非基本类型，请整改"
            all_not_include_set.add(param_type)
            break
    if len(error_msg) == 0:
        error_msg = "老铁没毛病"
    return param, return_type, error_msg


# 打印接口处理结果
def print_method_details(line, __file_path, classes, hide_for_class, is_system_api, f, ets_list, history_method_and_test_map):
    class_path = os.path.basename(os.path.realpath(__file_path))
    class_part = get_part_by_class_path(class_path)
    if classes == "接口定义":
        name, param = get_method_name_and_args(line)
        interface_classes = get_interface_classes(os.path.realpath(__file_path), class_path, name)
        # 获取参数列表
        param, return_type, console = get_param_by_line(name, line)
        class_name_param_return = os.path.basename(os.path.realpath(__file_path)) + "#" + name + "*" + param + "*" + return_type
        has_ets, ets_no, ets_path = get_ets_info(name, ets_list, class_name_param_return, history_method_and_test_map)
        if GET_ETS_INFO:
            print(class_path + "\t"  # 类名
                  + class_part + "\t"  # 所述部件
                  + classes + "\t"  # 分类
                  + interface_classes + "\t"  # 接口分类
                  + line + "\t"  # 定义
                  + str(hide_for_class) + "\t"  # hide
                  + str(is_system_api) + "\t"  # system api
                  + name + "\t"  # 函数名
                  + param + "\t"  # 参数
                  + return_type + "\t"  # 返回值
                  + class_name_param_return + "\t"  # 类名+接口名+参数+返回值
                  + console + "\t"  # 结论
                  + str(has_ets) + "\t"  # 是否有ets
                  + ets_no + "\t"  # ets数量
                  + ets_path,  # ets路径
                  file=f)
        else:
            print(class_path + "\t"  # 类名
                  + class_part + "\t"  # 所述部件
                  + classes + "\t"  # 分类
                  + interface_classes + "\t"  # 接口分类
                  + line + "\t"  # 定义
                  + str(hide_for_class) + "\t"  # hide
                  + str(is_system_api) + "\t"  # system api
                  + name + "\t"  # 函数名
                  + param + "\t"  # 参数
                  + return_type + "\t"  # 返回值
                  + class_name_param_return + "\t"  # 类名+接口名+参数+返回值
                  + console + "\t",  # 结论
                  file=f)
    else:
        class_name_param_return = os.path.basename(os.path.realpath(__file_path)) + "#" + line
        if GET_ETS_INFO:
            print(class_path + "\t" + class_part + "\t" + classes + "\tNA\t" + line + "\t"
                  + str(hide_for_class) + "\t" + str(is_system_api) + "\t"
                  + "NA\tNA\tNA\t" + class_name_param_return + "\t" + "NA\tNA\tNA\tNA\t",
                  file=f)
        else:
            print(class_path + "\t" + class_part + "\t" + classes + "\tNA\t" + line + "\t"
                  + str(hide_for_class) + "\t" + str(is_system_api) + "\t"
                  + "NA\tNA\tNA\t" + class_name_param_return + "\t" + "NA\t",
                  file=f)


def is_construction(current_class_name, current_line):
    if current_line.startswith('public %s' % current_class_name):
        return True
    else:
        return False


def get_ets_info(method_name, ets_list, class_name_param_return, history_method_and_test_map):
    if not GET_ETS_INFO:
        return False, 0, ""
    ets_no = 0
    ets_path = ""
    # 如果历史上已经有数据，则以历史数据为准；注意历史数据只更新是否关联ETS为TRUE的数据；
    # 如果不想更新历史数据，直接把history文件删掉或改个名字即可。
    if class_name_param_return in history_method_and_test_map:
        ets_info = history_method_and_test_map[class_name_param_return]
        print(ets_info.ets_test_content, ets_info.ets_test_no, ets_info.ets_test_content.strip())
        if ets_info.ets_test_has_or_not:
            return ets_info.ets_test_has_or_not, str(ets_info.ets_test_no), ets_info.ets_test_content.strip()
    # 判断是不是单例，单例默认为TRUE，NA，不涉及
    if method_name == "getDefault" or method_name == "getInstance":
        return True, "NA", "单例不涉及"
    # 遍历获取
    for ets_one_line in ets_list:
        ets_one_line_path = ets_one_line.split("@")[0]
        ets_one_line_content = ets_one_line.split("@")[1]
        has_match = method_name in ets_one_line_content
        if not has_match:
            continue
        if EXACT_MATCH:
            has_match = method_name.lower() in ets_one_line_path.lower()
        if has_match:
            if ets_one_line_path not in ets_path:
                ets_no = ets_no + 1
                if ets_no <= ETS_NO_MAX:
                    ets_path = ets_path + ets_one_line_path + " "
                else:
                    ets_path = ets_path + "."
    ets_path = ets_path.replace('\\', '/')
    return ets_no > 0, str(ets_no), ets_path


def get_part_by_class_path(class_path):
    _class_path = class_path.lower()
    if "vsim" in _class_path:
        return "天际通部件"
    else:
        return "通信部件"


# 可能输出：
# F接口（已下沉）
# 部件接口
# E接口默认实现
# E接口封装类
# E接口
# F接口封装类
# F接口
def get_interface_classes(full_path, class_path, name):
    if "hwPartInterface" in full_path:
        _full_path = full_path.replace(code_root, "").replace("\\", "/")
        if _full_path in project_list.check_project_list_f_hwsystemsdk:
            return "F接口（已下沉）"
        else:
            return "部件接口"
    _class_path = class_path.lower()
    result = ""

    if "hwCommInterface" in full_path:
        result = "E接口"
    if "hwext" in full_path:
        result = "F接口"
    if _class_path.endswith("ex.java") or _class_path.endswith("ext.java"):
        return result + "封装类"
    if _class_path.startswith("default"):
        return result + "默认实现"
    return result
```

Collect:
```
import os
import com.cc.python.interfacecount.check_project_list as project_list
from com.cc.python.interfacecount.CommonApi import GET_ETS_INFO, code_root

test_content_list = []


def deal_one_file(__file_path):
    my_file = open(__file_path, encoding='UTF-8')
    list_of_all_the_lines = my_file.readlines()
    class_name = os.path.basename(os.path.realpath(__file_path))
    index = __file_path.index(code_root)
    relative_path = __file_path[len(code_root):]
    current_method_name = "setUp_or_tearDown"
    for line in list_of_all_the_lines:
        # 去掉前后多余空格和换行符
        line = line.strip()
        # 过滤空行
        if len(line) == 0:
            continue
        # 过滤注释
        if line.startswith("//"):
            continue
        if line.startswith("*"):
            continue
        if line.startswith("/*"):
            continue
        # 过滤指定关键字
        if line.startswith("package"):
            continue
        if line.startswith("import"):
            continue
        if line.startswith("private"):
            continue
        if line.startswith("}"):
            continue
        if line.startswith("public void test"):
            current_method_name = line.split(" ")[2]
            left_bracket_index = current_method_name.index('(')
            current_method_name = current_method_name[:left_bracket_index]
            # print(current_method_name)
        all_include_patch_method_content = relative_path + "#" + current_method_name + "@" + line
        test_content_list.append(all_include_patch_method_content)
    pass


def deal_one_folder(__root_dir):
    for __root, __dirs, __files in os.walk(__root_dir):
        # 遍历某目录下的所有文件夹与文件的路径、输出中文乱码问题
        # 参考文章：http://blog.csdn.net/yongh701/article/details/46907383
        if '.git' in __root:
            continue
        # print(__root, __dirs, __files)
        for __file in __files:
            __file_path = os.path.join(__root, __file)
            if __file_path.endswith(".java"):
                deal_one_file(__file_path)


def get_content_list():
    if not GET_ETS_INFO:
        return None
    for file_or_path in project_list.ets_project_list:
        full_file_path = code_root + file_or_path
        print("full_file_path, %s" % full_file_path)
        if os.path.isdir(full_file_path):
            deal_one_folder(full_file_path)
        elif os.path.isfile(full_file_path):
            deal_one_file(full_file_path)
        else:
            print("error: %s" % full_file_path)
    return test_content_list


def get_history_method_test_map(__file_path):
    if not GET_ETS_INFO:
        return None
    print(__file_path)
    try:
        my_file = open(__file_path, "r", encoding='UTF-8')
    except FileNotFoundError:
        return {}
    list_of_all_the_lines = my_file.readlines()
    ets_info_map = {}
    for line in list_of_all_the_lines:
        line_split = line.split("\t")
        class_method_param_return_class = line_split[10]
        ets_test_has_or_not = line_split[12]
        ets_test_no = line_split[13]
        ets_test_content = line_split[14]
        ets_info_map[class_method_param_return_class] = EtsInfo(ets_test_has_or_not, ets_test_no, ets_test_content)
    return ets_info_map


class EtsInfo:
    ets_test_has_or_not = False
    ets_test_no = 0
    ets_test_content = ""

    def __init__(self, ets_test_has_or_not, ets_test_no, ets_test_content):
        self.ets_test_has_or_not = ets_test_has_or_not
        self.ets_test_no = ets_test_no
        self.ets_test_content = ets_test_content
        pass


if __name__ == '__main__':
    get_content_list()
```

RP：
```
pass_number_map = {}
fail_number_map = {}


def parser_result_file(__output_file_path, __test_result_file, test_content_map):
    print(test_content_map)
    my_file = open(__output_file_path, encoding='UTF-8')
    # for one_result in test_content_map:
    #     print(one_result)
    my_file = open(__test_result_file, encoding='UTF-8')
    list_of_all_the_lines = my_file.readlines()
    current_class = ""
    for line in list_of_all_the_lines:
        line = line.strip()
        if line.startswith("java"):
            continue
        if line.startswith("at"):
            continue
        if len(line) == 0:
            continue
        print(line)
        if line.startswith("com."):
            colon_index = line.find(":")
            current_class = line[:colon_index]
            pass_number_map[current_class] = line.__len__() - colon_index - 1
            fail_number_map[current_class] = 0
            # print(current_class + str(line.__len__() - colon_index - 1))
        if line.startswith("Error in"):
            fail_number_map[current_class] = fail_number_map[current_class] + 1
            method_name = line[len("Error in "): line.find("(")]
            if method_name.find("[") != -1:
                print("find [" + str(method_name.find("[")))
                method_name = method_name[:method_name.find("[")]
            print("method:" + method_name)
            class_name = line[line.rfind("(") + 1: line.rfind(")")]
            print("class:" + class_name)
            ets_result = test_content_map[class_name + "#" + method_name]
            ets_result.set_result("Fail")
        if line.startswith("."):
            pass_number_map[current_class] = pass_number_map[current_class] + line.__len__()
            # print(current_class + str(line.__len__()))
    print(test_content_map)
    pass
```

COLLECt:
```
import os
import com.cc.python.interfacecount.check_project_list as project_list
from com.cc.python.interfacecount.CommonApi import GET_ETS_INFO, code_root
from com.cc.python.interfacecount.ResultParser import parser_result_file

test_content_list = []
test_content_map = {}


class EtsResult:
    def __init__(self, class_name, method_name, current_result="Pass", history_result=None) -> None:
        super().__init__()
        self.class_name = class_name
        self.method_name = method_name
        self.current_result = current_result
        self.history_result = history_result

    def set_result(self, current_result, history_result=None):
        self.current_result = current_result
        self.history_result = history_result

    def __str__(self) -> str:
        return self.class_name + "\t" + self.method_name + "\t" + self.current_result + "\t" + self.history_result


def deal_one_file(__file_path):
    my_file = open(__file_path, encoding='UTF-8')
    list_of_all_the_lines = my_file.readlines()
    class_name = os.path.basename(os.path.realpath(__file_path))
    index = __file_path.index(code_root)
    relative_path = __file_path[len(code_root):]
    current_method_name = "setUp_or_tearDown"
    for line in list_of_all_the_lines:
        # 去掉前后多余空格和换行符
        line = line.strip()
        # 过滤空行
        if len(line) == 0:
            continue
        # 过滤注释
        if line.startswith("//"):
            continue
        if line.startswith("*"):
            continue
        if line.startswith("/*"):
            continue
        # 过滤指定关键字
        if line.startswith("package"):
            continue
        if line.startswith("import"):
            continue
        if line.startswith("private"):
            continue
        if line.startswith("}"):
            continue
        if line.startswith("public void test"):
            current_method_name = line.split(" ")[2]
            left_bracket_index = current_method_name.index('(')
            current_method_name = current_method_name[:left_bracket_index]
            print(current_method_name)
            # 统计历史运行结果的
            pkg_name_method = get_pkg_name_from_path(relative_path) + "#" + current_method_name
            # 暂时不写到文件里
            # print(pkg_name_method, file=output_file)
            test_content_map[pkg_name_method] = EtsResult(get_pkg_name_from_path(relative_path), current_method_name)
        # 统计历史ETS用例的，让他统计去，不管它
        all_include_patch_method_content = relative_path + "#" + current_method_name + "@" + line
        test_content_list.append(all_include_patch_method_content)
    pass


def get_pkg_name_from_path(_relative_path):
    src_index = _relative_path.find('src')
    _relative_path = _relative_path[src_index + 4:]
    _relative_path = _relative_path.replace(".java", "").replace("\\", ".")
    return _relative_path


def deal_one_folder(__root_dir):
    for __root, __dirs, __files in os.walk(__root_dir):
        # 遍历某目录下的所有文件夹与文件的路径、输出中文乱码问题
        # 参考文章：http://blog.csdn.net/yongh701/article/details/46907383
        if '.git' in __root:
            continue
        # print(__root, __dirs, __files)
        for __file in __files:
            __file_path = os.path.join(__root, __file)
            if __file_path.endswith(".java"):
                deal_one_file(__file_path)


def get_content_list():
    if not GET_ETS_INFO:
        return None
    for file_or_path in project_list.ets_project_list:
        full_file_path = code_root + file_or_path
        print("full_file_path, %s" % full_file_path)
        if os.path.isdir(full_file_path):
            deal_one_folder(full_file_path)
        elif os.path.isfile(full_file_path):
            deal_one_file(full_file_path)
        else:
            print("error: %s" % full_file_path)
    return test_content_list


def get_history_method_test_map(__file_path):
    if not GET_ETS_INFO:
        return None
    print(__file_path)
    try:
        my_file = open(__file_path, "r", encoding='UTF-8')
    except FileNotFoundError:
        return {}
    list_of_all_the_lines = my_file.readlines()
    ets_info_map = {}
    for line in list_of_all_the_lines:
        line_split = line.split("\t")
        class_method_param_return_class = line_split[10]
        ets_test_has_or_not = line_split[12]
        ets_test_no = line_split[13]
        ets_test_content = line_split[14]
        ets_info_map[class_method_param_return_class] = EtsInfo(ets_test_has_or_not, ets_test_no, ets_test_content)
    return ets_info_map


class EtsInfo:
    ets_test_has_or_not = False
    ets_test_no = 0
    ets_test_content = ""

    def __init__(self, ets_test_has_or_not, ets_test_no, ets_test_content):
        self.ets_test_has_or_not = ets_test_has_or_not
        self.ets_test_no = ets_test_no
        self.ets_test_content = ets_test_content
        pass


if __name__ == '__main__':
    output_file_path = code_root + "test_.txt"
    output_file = open(output_file_path, "w+")
    get_content_list()
    test_result_path = code_root + "test_result.txt"
    parser_result_file(output_file_path, test_result_path, test_content_map)
```