通过浏览器审查元素解析真实网页地址和使用Selenium模拟浏览器的方法

***

***
自动下载webdriver以及chrome版本：

***
# from win32com.client import Dispatch
# import re
# import stat,zipfile,os,psutil
# import requests
# from lxml import etree
# import time
#
# class auto_download_chromedrive(object):
#     def __init__(self):
#         self.chromedrive_url = "https://chromedriver.chromium.org/downloads"
#         self.local_chrome_paths = [r"C:\Program Files\Google\Chrome\Application\chrome.exe",
#                                    r"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe"]
#
#         self.headers = {'content-type': 'application/json',
#                         'User-Agent': 'Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:22.0) Gecko/20100101 Firefox/22.0'}
#     def get_version_via_com(self, filename):
#         parser = Dispatch("Scripting.FileSystemObject")
#         try:
#             version = parser.GetFileVersion(filename)
#         except Exception:
#             return None
#         return version
#     def get_chromedriver_urls(self):
#         try:
#             r = requests.Session()
#             response = r.get(self.chromedrive_url, headers=self.headers,verify=False)
#             print(response.status_code, response.encoding)
#             html = etree.HTML(response.text, etree.HTMLParser())  # 解析HTML文本内容
#             version_href = html.xpath(".//strong//..//@href")
#             print("all chrome browser versions can be choosed:")
#             for href in version_href:
#                 print(href)
#
#             return version_href
#         except Exception:
#             return None
#     def download_chromadrive(self, url):
#         try:
#             r = requests.Session()
#             response = r.get(url, headers=self.headers,verify=False)
#             if response.status_code == 200:
#                 with open("chromedriver_win32.zip", "wb") as f:
#                     f.write(response.content)
#                     print("下载完成")
#                     return 1
#             else:
#                 print('Url请求返回错误，错误码为： %d' % response.status_code)
#                 return None
#         except Exception:
#             print("request download chromedriver_win32.zip failed!")
#             return None
#     def find_local_version(self, loc_ver, all_ver):
#         """
#         :param loc_ver: 本地浏览器的版本
#         :param all_ver: 下载的所有版本浏览器版本
#         :return: 找到匹配的，return url,否则return None
#         """
#         for href in all_ver:
#             try:
#                 res = re.search(r"path=(.*?)/", href)
#                 find_ver = res.group(1).split(".")[0] #截取大版本
#                 if loc_ver == find_ver:
#                     return href
#             except Exception:
#                 continue
#
#         print("not find match chrome browser{} version!".format(loc_ver))
#         return None
#     def kill_process(self, process_name):
#         print("检测{}进程是否存在，存在则杀掉。".format(process_name))
#         pl = psutil.pids()
#         for pid in pl:
#             if psutil.Process(pid).name() == process_name:
#                 print('{} 存在进程中,杀掉'.format(process_name))
#                 os.popen('taskkill /f /im %s' %process_name)
#                 return pid
#         print('{} 不存在进程中。'.format(process_name))
#         return None
#
#     def unzip(self):
#         self.kill_process("chromedriver.exe")
#         print("去除旧版本chromedriver_win32文件夹内文件的只读属性(如果是只读)")
#         old_driver_path = os.path.join(os.getcwd(), "chromedriver_win32")
#         if os.path.exists(old_driver_path):
#             for sub_file in os.listdir(old_driver_path):
#                 os.chmod(os.path.join(old_driver_path, sub_file), stat.S_IRWXU)
#         time.sleep(1) #这个delay必须要有，os操作还是需要时间的
#         print('''解压 chromedriver_win32.zip,覆盖旧版本''')
#         zFile = zipfile.ZipFile(os.path.join(os.getcwd(), "chromedriver_win32.zip"), "r")
#         for fileM in zFile.namelist():
#             zFile.extract(fileM, old_driver_path)
#         zFile.close()
#
#
#     def start(self):
#         '''读取本地chrome version'''
#         version = list(filter(None, [self.get_version_via_com(p) for p in self.local_chrome_paths]))[0]
#         if not version:
#             print("check chrome browser version failed!")
#             return None
#         print("chrome browser version:", version)
#         '''下载网页端与本地匹配的chromedriver.exe'''
#         version_href = self.get_chromedriver_urls()
#         if not version_href:
#             print("request %s failed!"%self.chromedrive_url)
#             return None
#
#         find_url = self.find_local_version(version.split(".")[0], version_href)
#         print("找到匹配的版本:\n%s"%find_url)
#         if not find_url:
#             return None
#         version_num = re.search(r"path=(.*?)/", find_url).group(1)
#         find_url_2 = find_url.rsplit('/', 2)[0]
#         new_url = "{}/{}/chromedriver_win32.zip".format(find_url_2, version_num)
#         print("downloading......\n%s"%new_url)
#         ret = self.download_chromadrive(new_url)
#         if not ret:
#             return None
#         self.unzip()
#
# if __name__ == "__main__":
#     chrome = auto_download_chromedrive()
#     chrome.start()
#



'''

使用 comtypes 库来替换 win32com.client

'''

import re
import stat,zipfile,os,psutil
import requests
from lxml import etree
import time
import comtypes.client

class auto_download_chromedrive(object):
    def __init__(self):
        self.chromedrive_url = "https://chromedriver.chromium.org/downloads"
        self.local_chrome_paths = [r"C:\Program Files\Google\Chrome\Application\chrome.exe",
                                   r"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe"]

        self.headers = {'content-type': 'application/json',
                        'User-Agent': 'Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:22.0) Gecko/20100101 Firefox/22.0'}
    def get_version_via_com(self, filename):
        parser = comtypes.client.CreateObject("Scripting.FileSystemObject")
        try:
            version = parser.GetFileVersion(filename)
        except Exception:
            return None
        return version
    def get_chromedriver_urls(self):
        try:
            r = requests.Session()
            response = r.get(self.chromedrive_url, headers=self.headers,verify=False)
            print(response.status_code, response.encoding)
            html = etree.HTML(response.text, etree.HTMLParser())  # 解析HTML文本内容
            version_href = html.xpath(".//strong//..//@href")
            print("all chrome browser versions can be choosed:")
            for href in version_href:
                print(href)

            return version_href
        except Exception:
            return None
    def download_chromadrive(self, url):
        try:
            r = requests.Session()
            response = r.get(url, headers=self.headers,verify=False)
            if response.status_code == 200:
                with open("chromedriver_win32.zip", "wb") as f:
                    f.write(response.content)
                    print("下载完成")
                    return 1
            else:
                print('Url请求返回错误，错误码为： %d' % response.status_code)
                return None
        except Exception:
            print("request download chromedriver_win32.zip failed!")
            return None
    def find_local_version(self, loc_ver, all_ver):
        """
        :param loc_ver: 本地浏览器的版本
        :param all_ver: 下载的所有版本浏览器版本
        :return: 找到匹配的，return url,否则return None
        """
        for href in all_ver:
            try:
                res = re.search(r"path=(.*?)/", href)
                find_ver = res.group(1).split(".")[0] #截取大版本
                if loc_ver == find_ver:
                    return href
            except Exception:
                continue

        print("not find match chrome browser{} version!".format(loc_ver))
        return None
    def kill_process(self, process_name):
        print("检测{}进程是否存在，存在则杀掉。".format(process_name))
        pl = psutil.pids()
        for pid in pl:
            if psutil.Process(pid).name() == process_name:
                print('{} 存在进程中,杀掉'.format(process_name))
                os.popen('taskkill /f /im %s' %process_name)
                return pid
        print('{} 不存在进程中。'.format(process_name))
        return None

    def unzip(self):
        self.kill_process("chromedriver.exe")
        print("去除旧版本chromedriver_win32文件夹内文件的只读属性(如果是只读)")
        old_driver_path = os.path.join(os.getcwd(), "chromedriver_win32")
        if os.path.exists(old_driver_path):
            for sub_file in os.listdir(old_driver_path):
                os.chmod(os.path.join(old_driver_path, sub_file), stat.S_IRWXU)
        time.sleep(1) #这个delay必须要有，os操作还是需要时间的
        print('''解压 chromedriver_win32.zip,覆盖旧版本''')
        zFile = zipfile.ZipFile(os.path.join(os.getcwd(), "chromedriver_win32.zip"), "r")
        for fileM in zFile.namelist():
            zFile.extract(fileM, old_driver_path)
        zFile.close()


    def start(self):
        '''读取本地chrome version'''
        version = list(filter(None, [self.get_version_via_com(p) for p in self.local_chrome_paths]))[0]
        if not version:
            print("check chrome browser version failed!")
            return None
        print("chrome browser version:", version)
        '''下载网页端与本地匹配的chromedriver.exe'''
        version_href = self.get_chromedriver_urls()
        if not version_href:
            print("request %s failed!"%self.chromedrive_url)
            return None

        find_url = self.find_local_version(version.split(".")[0], version_href)
        print("找到匹配的版本:\n%s"%find_url)
        if not find_url:
            return None
        version_num = re.search(r"path=(.*?)/", find_url).group(1)
        find_url_2 = find_url.rsplit('/', 2)[0]
        new_url = "{}/{}/chromedriver_win32.zip".format(find_url_2, version_num)
        print("downloading......\n%s"%new_url)
        ret = self.download_chromadrive(new_url)
        if not ret:
            return None
        self.unzip()

if __name__ == "__main__":
    chrome = auto_download_chromedrive()
    chrome.start()


***

测试脚本：

***
#
# from selenium import webdriver
# from selenium.common.exceptions import SessionNotCreatedException    #导入NoSuchElementException
# import time
# from adownload_driver import auto_download_chromedrive
#
# class MySelenium(object):
#     def __init__(self):
#         self.basic_url = "https://www.baidu.com/"
#         self.executable_path = r"C:\Program Files\Google\Chrome\Application\chromedriver.exe"
#         self.headers = {'content-type': 'application/json',
#                         'User-Agent': 'Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:22.0) Gecko/20100101 Firefox/22.0'}
#
#     @property
#     def start_driver(self):
#         try:
#             self.browser = webdriver.Chrome(executable_path=self.executable_path)
#             self.browser.maximize_window()
#         except SessionNotCreatedException:
#             print("Chrome version unmatch. ")
#
#             chrome = auto_download_chromedrive()
#             if chrome.start():
#                 return 1
#             else:
#                 return None
#         return 1
#
#     def request_url(self, url):
#         """
#         :param url:
#         """
#         self.browser.get(url = url)
#
# if __name__ == '__main__':
#
#         start_time = time.time()
#         ms = MySelenium()
#         print(ms)
#         print(ms.start_driver)
#         if ms.start_driver:
#                 ms.request_url(ms.basic_url)
#             #ms.close()
#         test_time = time.strftime("%H:%M:%S", time.gmtime(time.time() - start_time))
#         print(test_time)

from selenium import webdriver
from selenium.common.exceptions import SessionNotCreatedException    # 导入SessionNotCreatedException异常，用于处理浏览器版本与ChromeDriver不匹配的情况
import time
from adownload_driver import auto_download_chromedrive    # 导入自定义的类，用于自动下载和安装匹配的ChromeDriver

class MySelenium(object):
    def __init__(self):
        self.basic_url = "https://www.baidu.com/"    # 设置基本URL为百度首页
        self.executable_path = r"C:\Program Files\Google\Chrome\Application\chromedriver.exe"    # 设置ChromeDriver的路径
        self.headers = {'content-type': 'application/json',    # 设置请求头
                        'User-Agent': 'Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:22.0) Gecko/20100101 Firefox/22.0'}

    @property
    def start_driver(self):
        try:
            self.browser = webdriver.Chrome(executable_path=self.executable_path)    # 尝试启动Chrome浏览器
            self.browser.maximize_window()    # 最大化浏览器窗口
        except SessionNotCreatedException:
            print("Chrome version unmatch. ")    # 打印版本不匹配的提示信息

            chrome = auto_download_chromedrive()    # 创建auto_download_chromedrive类的实例
            if chrome.start():    # 尝试自动下载和安装匹配的ChromeDriver
                return 1
            else:
                return None
        return 1    # 返回1表示浏览器启动成功

    def request_url(self, url):
        """
        :param url: 要打开的URL
        """
        self.browser.get(url = url)    # 使用Selenium的get方法打开指定的URL

if __name__ == '__main__':
    start_time = time.time()    # 记录开始时间
    ms = MySelenium()    # 创建MySelenium类的实例
    print(ms)    # 打印实例
    print(ms.start_driver)    # 打印启动浏览器结果
    if ms.start_driver:    # 如果浏览器启动成功
        ms.request_url(ms.basic_url)    # 打开基本URL
    test_time = time.strftime("%H:%M:%S", time.gmtime(time.time() - start_time))    # 计算并格式化测试时间
    print(test_time)    # 打印测试时间



***
