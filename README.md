1. Navigate to https://www.tutorialspoint.com/selenium/practice/slider.php and move the slider to some pixel

package assignmentSele;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.interactions.Actions;

public class Assign9 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		
		 WebDriver driver = new ChromeDriver();

	        driver.manage().window().maximize();
	        driver.get("https://www.tutorialspoint.com/selenium/practice/slider.php");
	        
	        WebElement slider = driver.findElement(
	                By.xpath("//input[@type='range']"));

	        Actions action = new Actions(driver);
	        action.dragAndDropBy(slider, 100, 0).perform();

	        System.out.println("Slider moved successfully");

	        driver.quit();
	    }
}

2. Frames:
Navigate to https://www.tutorialspoint.com/selenium/practice/frames.php and click "Selenium Tutorial" link inside the iframe1

package SeleniumPractice;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

public class IframeExample {

    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();
        driver.manage().window().maximize();
        driver.get("https://www.tutorialspoint.com/selenium/practice/frames.php");
        WebElement frame = driver.findElement(By.xpath("//iframe[@src='new-tab-sample.php']"));
        driver.switchTo().frame(frame);
        driver.findElement(By.linkText("Selenium Tutorial")).click();

        System.out.println("Clicked Selenium Tutorial link");
        driver.switchTo().defaultContent();

        driver.quit();
    }
}


